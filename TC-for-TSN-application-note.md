# Setting up the test bed
[Traffic Control](https://man7.org/linux/man-pages/man8/tc.8.html) is a Linux package programmed to operate on the application layer. Although tc comes with a wide array of implementations in terms of QoS implementation, in this application note we will be focusing on the TSN aspects of it. For the test bed, three computers running Linux are deployed in the following configuration:
<p align="center">
  <img 
    width="500"
    height="500"
    src="https://raw.githubusercontent.com/torressantiago/TSNOverP4/cf7a2bcef08ab48ad28bce24760945f6542c2709/Doc/tcnet.svg"
  >
</p>

In the picture above the computer acting as a switch will be configured as a bridge so that it can have switch functionalities on the ports included in the bridged network interface. In the original setup an Intel I210 based NIC is used, but this setup cab be done on any interface that has at least 8 queues available. A quick way to check if the interface is compatible with this implementation would be to use ethtool.
```
# ethtool -l enp2s0f1# enp2s0f1 is the interface on br0 that is connected to Host2
Channel parameters for enp2s0f1:
Pre-set maximums:
RX:             0
TX:             0
Other:          0
Combined:       8
Current hardware settings:
RX:             0
TX:             0
Other:          0
Combined:       8
```
Its important to note that you could run into a configuration where some of the queues are already in use. Then you would have to check if those queues can be remapped or are preset to rx and tx, in which case you would be out of luck.

Once you've checked the compatibility of your card, the bridge can be set up using the configuration shown above.
```bash
#!/bin/sh

test=`brctl show|grep br0`

if [ -z "$test" ]
then
    # -- Bridge config --
    # bridge interface creation
    sudo brctl addbr br0

    # Set devices to promiscuous mode so that switching at L2 can be done
    sudo ip link set dev enp2s0f0 promisc on
    sudo ip link set dev enp2s0f1 promisc on

    # Add interfaces to bridge
    # NOTE once this is done, these interfaces are not usable for anything else
    sudo brctl addif br0 enp2s0f0
    sudo brctl addif br0 enp2s0f1

    # Bring up the interface
    sudo ip link set dev br0 up
fi
# remember to update iproute2 - kernel 5.0 and up is needed
```
The script shown above configures the bridge and sets the interfaces in promiscuous mode so that traffic can be parsed and the match+action rules can take place. It first checks the presence of a bridge with the same name assigned, this works as a try statement. Then, it will configure the interfaces to be part of the bridge. Finally, the bridge is set up. 

The next step is to configure said queues to behave according to 801.1Qav and 801.1Qbv. Because tc works on the application layer, it cannot read the VLAN tag to determine the queue to which the packet belongs to. Instead, you must map the priority to ports at the bridge level. Using *iptables* this can be done either by modifying the packet to set the SKB's priority (the internal kernel data structure for managing packets) according to the VLAN tag or modifying it to set the priority according to the port used by the packet. One important consideration is that by doing this, the switch will no longer work at L2 but, much higher, in the application layer. It goes without saying that this isn't intended for the production-side of TSN switches. 

For simplicity, we have chosen to use ports 7777 and 6666 to map to priorities 0 and 1 respectively. These priorities will be mapped to specified queues later on. 

To set the priority by the ports used, we can use the mangle table from *iptables* to modify the packet. The priority field of the SKB is set using the *-j CLASSIFY* with *–set-class FROM:TO*. As a remark, eventhough the class is set, it will be up to the scheduler implemented in *tc* to assign the packet to a specified queue. The argument *-A POSTROUTING* appends a rule to the POSTROUTING chain, which is invoked after the forwarding decision. All this process is performed prior to the packets arrival to the qdisc (tc implementation of the QoS scheduler). Finally, we will be using UDP packets, since it mimics the behavior of what would be done at L2. These can be matched by the protocol argument *-p*, and the destination port by *-dport*. As an observation, for each traffic class, you need to set up a corresponding classifier rule.

```bash
# -- Switching configuration --
# Since a bridge works mostly on L2, the packet has to be modified so that tc (that works on higher levels) can schedule correctly
# Here the class is set according to the port used
# TODO to achieve real TSN behaviour, instead of ports, the VLAN tag must be used to set priority
sudo iptables -t mangle -A POSTROUTING -p udp --dport 6666 -j CLASSIFY --set-class 0:1
sudo iptables -t mangle -A POSTROUTING -p udp --dport 7777 -j CLASSIFY --set-class 0:0

# Configure the kernel to work according to the rules set by the iptables commands from above
sudo modprobe br_netfilter
sudo echo 1 > /proc/sys/net/bridge/bridge-nf-call-iptables
sudo echo 1 > /proc/sys/net/bridge/bridge-nf-call-ip6tables
```
In some cases, only setting the iptables rules is not sufficient and the kernel has to be updated. We do that with the modprobe command and writing to the respective file that manages said iptables in a bridge configuration. 

If you're looking to use the VLAN tag instead, the same approach can be used, where the following command has to replace the iptables rule in the above script.
```bash
sudo ip link add link enp2s0f0 name eth0.5 type vlan id 5 egress-qos-map 2:2 3:3
```
This example maps SO_PRIORITY 2 into PCP 2 and SO_PRIORITY 3 into PCP 3.

Finally, we're ready to setup the *qdisc* according to the network's architect specification. For our test bed, we have two different implementations. One to test the behavior of each *qdisc* 

<p align="center">
  <img 
    src="https://raw.githubusercontent.com/torressantiago/TSNOverP4/cf7a2bcef08ab48ad28bce24760945f6542c2709/Doc/CBSDesign.svg"
  >
</p>
First the cbs qdisc test bed. Here we set two classes mapped to ports 7777 and 6666. The first one is throttled by a Credit Based Shaper whereas the other one isn't. In terms of behaviour, we expect that class A spends all of its credit, for the time it recuperates it, the throughput is equal to zero, and in the case credit is available to spend, the throughput returns to the one set by the NIC. 

Then, a test bed for the TAS qdisc. Here, since traffic is divided into a time constrained one and a best effort one, every queue is subject to the qdisc. Like in the previous testbed, ports 7777 and 6666 are assigned to one of the two classes.
<p align="center">
  <img 
    src="https://github.com/torressantiago/TSNOverP4/blob/main/Doc/TASDesign.svg"
  >
</p>

To setup the different qdiscs for the different test beds the following script is used:
```bash
#!/bin/bash
if [ $1 == "TAS" ]
then
    # Set the QoS rules for TAS
    tc qdisc replace dev enp2s0f1 parent root handle 100 taprio \
    num_tc 2 \
    map 1 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 \
    queues 1@0 1@1 \
    base-time 1554445635681310809 \
    sched-entry S 01 80000000 sched-entry S 02 20000000 \
    clockid CLOCK_TAI
elif [ $1 == "CBS" ]
then
    # Limit max speed of output port
    sudo ethtool -s enp2s0f1 10 autoneg off
    # priority queue
    tc qdisc add dev enp2s0f1 handle 100: parent root mqprio num_tc 3 \
            map 2 2 1 0 2 2 2 2 2 2 2 2 2 2 2 2 \
            queues 1@0 1@1 2@2 \
            hw 0
    tc qdisc replace dev enp2s0f1 parent 100:4 cbs \
            locredit -62500 hicredit 750000 sendslope -50000000 idleslope 50000000
    # These values are obtained from the following parameters,
    # idleslope is 50Mbit/s, the transmission rate is 100Mbit/s and the
    # maximum interfering frame size is 1500 bytes.
else
    # defaulting to TAS
    # Set the QoS rules for TAS
    tc qdisc replace dev enp2s0f1 parent root handle 100 taprio \
    num_tc 2 \
    map 1 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 \
    queues 1@0 1@1 \
    base-time 1554445635681310809 \
    sched-entry S 01 80000000 sched-entry S 02 20000000 \
    clockid CLOCK_TAI
fi
```
For the taprio qdisc configuration there are 8 arguments. The first two belong to the generic qdisc configuration and the rest to the taprio configuration in specific. To configure the qdisc, the target interface must be specified as well as a unique ID. For the taprio configuration, we begin by specifying the number of priorities to be used. By default, tc is able to configure up to 16 queues, although as stated previously, at least 8 are necessary for the configuration to work. That means that there can be up to 16 priorities, nevertheless, a lower number of queues can be specified if we want to map a specific priority to multiple queues. That is what is done in the second argument, for each of the 16 queues (even if they're non existent), a priority is mapped. Then using the same model from the iptables (*FROM:TO*), the priorities are specified for each queue. *base-time* specifies the start time of the schedule. If the specified time is in the past, the schedule starts as soon as possible, aligning the start cycle specified by the GCL. *sched-entry* defines one entry in the cycle, which is executed in order. Each entry has the format: |CMD|GATE|MASK INTERVAL|. CMD defines the command that is executed for each interval, the commands defined are “S”: SetGates, which defines that the traffic classes defined in GATE MASK will be open for this interval “H”: Set-And-Hold-MAC, has the same meaning as SetGates, with the addition that preemption is disabled during this interval; “R”: Set-And-Release-MAC, has the same meaning as SetGates, with the addition that preemption is enabled during this interval; GATE MASK defines to which traffic classes the command is applied, specified as a bit mask, with bit 0 referring to traffic class 0 (TC 0) and bit N to traffic class N (TC N). INTERVAL defines the duration of each interval in nanoseconds. Here we have defined a time constrained queue that lasts 80 ms and a Best Effort queue that lasts 20 ms.

For cbs in contrast, a priority queue qdisc must be set prior to cbs configuration. As a preamble, the speed of the network card is reduced. This is made in order to be able to easily create congestion on the queue so that it can be tested out. Then, the priority queue is configured. Here the parameters are the same, but one, as the ones used in TAS but one, *hw*. The *hw* paramater indicates if there will be hardware offload, which is usually not the case unless the NIC used supports it. For the CBS qdisc configuration, the [man page](https://man7.org/linux/man-pages/man8/tc-cbs.8.html) is a great reference and is cited below:

* **idleslope:** 
    Idleslope is the rate of credits that is accumulated (in
    kilobits per second) when there is at least one packet
    waiting for transmission.  Packets are transmitted when
    the current value of credits is equal or greater than
    zero. When there is no packet to be transmitted the amount
    of credits is set to zero. This is the main tunable of the
    CBS algorithm and represents the bandwidth that will be
    consumed.  Note that when calculating idleslope, the
    entire packet size must be considered, including headers
    from all layers (i.e. MAC framing and any overhead from
    the physical layer), as described by IEEE 802.1Q-2014
    section 34.4.

    As an example, for an ethernet frame carrying 284 bytes of
    payload, and with no VLAN tags, you must add 14 bytes for
    the Ethernet headers, 4 bytes for the Frame check sequence
    (CRC), and 20 bytes for the L1 overhead: 12 bytes of
    interpacket gap, 7 bytes of preamble and 1 byte of start
    of frame delimiter. That results in 322 bytes for the
    total packet size, which is then used for calculating the
    idleslope.

* **sendslope:** 
    Sendslope is the rate of credits that is depleted (it
    should be a negative number of kilobits per second) when a
    transmission is occurring. It can be calculated as
    follows, (IEEE 802.1Q-2014 Section 8.6.8.2 item g):

    sendslope = idleslope - port_transmit_rate

* **hicredit:** 
    Hicredit defines the maximum amount of credits (in bytes)
    that can be accumulated. Hicredit depends on the
    characteristics of interfering traffic,
    'max_interference_size' is the maximum size of any burst
    of traffic that can delay the transmission of a frame that
    is available for transmission for this traffic class,
    (IEEE 802.1Q-2014 Annex L, Equation L-3):

    hicredit = max_interference_size * (idleslope /
    port_transmit_rate)

* **locredit:** 
    Locredit is the minimum amount of credits that can be
    reached. It is a function of the traffic flowing through
    this qdisc (IEEE 802.1Q-2014 Annex L, Equation L-2):

    locredit = max_frame_size * (sendslope /
    port_transmit_rate)

* **offload:** 
    When offload is 1, cbs(8) will try to configure the
    network interface so the CBS algorithm runs in the
    controller. The default is 0.

# Results
After implementing the different qdiscs, a testing mechanism must be put in place. Below are proposed ways of doing so by using prepackaged software such as tcpdump, iperf3 and netcat. Nevertheless, these all work on the application layer. If your implementation requires staying on L2, you might be better off writing code for the interfaces yourself using raw sockets.

## TAS testing mechanism
### Emitter
````bash
#!/bin/bash
# send
HOST=192.168.0.200 # change with the respective port to be used as egress on bridge
PORTPRI0=7777
PORTPRI1=6666

i=0

echo "Sending to: $HOST"

while [[ $i -le 1000 ]]
do
    if [[ $(($i % 2)) -eq 0 ]]
    then
        # echo $i
        # echo $(($i % 2))
        echo "Message on port: $PORTPRI0 @date `date +%T.%6N`"
        echo "TAS" |nc -4u -w0 $HOST $PORTPRI0
    else
        # echo $i
        echo "Message on port: $PORTPRI1 @date `date +%T.%6N`"
        echo "TAS" |nc -4u -w0 $HOST $PORTPRI1
    fi
    let i++
done
````
### Receiver
````bash
#!/bin/bash

# Capture packets
sudo tcpdump -w rawpackets -i enp2s0f0 port '(7777 or 6666)'
sudo chown root rawpackets
sudo tcpdump -r rawpackets > packetdata
cut -b 1-16,51-54 packetdata > parsedpacketdata
````
The first script will generate packets as fast as it can alternating between ports 7777 and 6666 and it will be up to the bridge to schedule them correctly. The receiver will listen for packets incoming using those ports and register the arrival timestamps and dumped them into a parsed file. Then using python or MATLAB, the dumps can be analyzed. The configuration results in the following:


<p align="center">
  <img 
    src="https://github.com/torressantiago/TSNOverP4/blob/main/Doc/Figure_2.svg"
  >
</p>
In the figure above is shown the expected behavior. We can also extract that the added overhead by tc is 650us. We must remember that tc runs on Linux which doesn't come by default with a Real-Time Kernel, meaning that we can't expect tc to be interrupted at a precise time to schedule traffic or to end a time slot. We also observe no presence of a guard band. This is normal behavior since it is not implemented in tc. Finally, we observe that the TAS period of 0.1 ms is not respected. We have to consider that the timestamps are obtained on the receiving end and not at the switch level. This means that we must consider the delay it takes the packet to go from the switch to the host. On average, for this implementation, the delay was 1.38 ms which means the added time to each TAS period is 2.72 ms instead of 4.1 ms which is what is shown in the graph. Still this overhead is not negligible and must be considered when implementing a solution of this kind. 

## CBS
### Emitter
```bash
#!/bin/bash
# send
HOST=192.168.0.200 # change with the respective port to be used as egress on bridge
DEST=192.168.0.100
PORTPRI0=7777
PORTPRI1=6666

THREADS=10

iperf3 -c $HOST -B $DEST -p $PORTPRI0 -t 300 --parallel $THREADS --udp -J > sendoutput.json
#iperf3 -c 192.168.0.200 -B 192.168.0.100 -p 7777 -t 60 --parallel 100 --udp
```
### Receiver
```bash
#!/bin/bash
PORTPRI0=7777
iperf3 -s -p $PORTPRI0 -J > packetdata.json
echo `jq . packetdata.json` > packetdata_formatted.json
```

In contrast to what was done to test TAS performance, iperf3 was used this time around. Since the goal is to saturate the CBS driven queue, iperf3 is perfect since it allows seamless generation of concurrent traffic on the same destination port. An iperf3 listener is set on the reception side and both sent and received data is captured into a json file. Those files can be then parsed using python or MATLAB to plot the results.
<p align="center">
  <img 
    src="https://github.com/torressantiago/TSNOverP4/blob/main/Doc/Figure_1.svg"
  >
</p>
Even though the time constrained data was throttled, we observe the behavior expected. Whenever the shaper has run out of credits, the throughput goes down to zero up until it accumulates sufficient credit to be able to send again. 