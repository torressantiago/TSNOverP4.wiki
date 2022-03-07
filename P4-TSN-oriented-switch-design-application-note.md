# Introduction
P4 is an SDN language that allows the user to program the control plane as well as the data plane. Before P4, SDN API's like OpenFlow would only allow to program the control plane. This makes P4 an attractive solution if switch-side characteristics are needed to be soft in the network implementation. The use case of this application note is to design a P4 oriented switch that targets TSN applications. As stated in the [home page](https://github.com/torressantiago/TSNOverP4/wiki), the multi-target V1model doesn't allow to program the traffic manager, and therefore, a multi-target solution in P4 that targets TSN is impossible since shaping, synchronization and scheduling is not modular in the language. Nevertheless, an implementation of a software switch that offloads the traffic management abilities to other implementations such as *tc* is possible and is what is done in this application note.
# P4 switch design
A P4 switch must respect the pipeline shown below. In this pipeline, the packet is received, parsed, as a preamble a match+action rule is done on the spot with the information immediately present on the arriving frame, then a buffer is put in place in case the user needs to modify the frame and directly afterwards a postamble match+action rule is applied. Once these steps have taken place, the frame will already have been assigned an output interface and an egress action of the frame is performed. 
<p align="center">
  <img 
    src="https://github.com/torressantiago/TSNOverP4/blob/main/Doc/P4ForwardingModel.svg"
  >
</p>
The most simple way to model each block of this pipeline, in particular the match+action blocks is by a state diagram. For our implementation, we only need to ensure that the ethertype of the frame corresponds to the VLAN TAG (0x8100). Therefore the following state diagram is placed in the first match+action block of the pipeline.

<p align="center">
  <img 
    src="https://github.com/torressantiago/TSNOverP4/blob/main/Doc/StateDiagram.svg"
  >
</p>
The sequence is simple. Since TSN traffic is at most L2, we only need to parse ethernet and check that the VLAN TAG is present. If it is not the case, then the frame is dropped.

An implementation of such state diagram can be found [here](https://github.com/torressantiago/TSNOverP4/blob/main/EthernetSwitch/EthernetSwitch.p4).

# Testing the switch
The simplest way to test the switch is by downloading the official P4 VM which comes with all the dependencies needed to test the P4 implementation in a mininet network. The next option available is to install all the dependencies locally and install p4runtime, the P4 compiler locally. The whole process for both options is described in the official P4 tutorial [here](https://github.com/torressantiago/TSNOverP4/blob/main/EthernetSwitch/EthernetSwitch.p4). Still the first solution is the preferred way of testing implementations and is what will be used in this application note. 

Once the dependencies for compiling P4 are installed, using the mininet's python API and P4Runtime(P4's compiler and SDN Controller), the network can be created and tested. As a preamble, a json file must be specified so that the P4 code can match its defined tables with the actual network topology. An example of this file can be found below.
```json
{
  "target": "bmv2",
  "p4info": "build/EthernetSwitch.p4.p4info.txt",
  "bmv2_json": "build/EthernetSwitch.json",
  "table_entries": [
    {
      "table": "MyIngress.dmac",
      "default_action": true,
      "action_name": "MyIngress.drop",
      "action_params": { }
    },
    {
      "table": "MyIngress.dmac",
      "match": {
        "hdr.ethernet.dstAddr": "08:00:00:00:01:11"
      },
      "action_name": "MyIngress.forward",
      "action_params": {
        "port": 1
      }
    },
    {
      "table": "MyIngress.dmac",
      "match": {
        "hdr.ethernet.dstAddr": "08:00:00:00:02:22"
      },
      "action_name": "MyIngress.forward",
      "action_params": {
        "port": 2
      }
    },
    {
      "table": "MyIngress.dmac",
      "match": {
        "hdr.ethernet.dstAddr": "08:00:00:00:03:33"
      },
      "action_name": "MyIngress.forward",
      "action_params": {
        "port": 3
      }
    }
  ]
}
```
This json file must be defined for each switch present in the implementation. In this file is specified the targeted model, and the switch's table entries. 

Now P4Runtime must be used within the mininet API in order to deploy the switch implementation. An extract of this is shown in the following code.
```python
def writeTunnelRules(p4info_helper, ingress_sw, egress_sw, tunnel_id,
                     dst_eth_addr, dst_ip_addr):
    """
    Installs three rules:
    1) An tunnel ingress rule on the ingress switch in the ipv4_lpm table that
       encapsulates traffic into a tunnel with the specified ID
    2) A transit rule on the ingress switch that forwards traffic based on
       the specified ID
    3) An tunnel egress rule on the egress switch that decapsulates traffic
       with the specified ID and sends it to the host
    :param p4info_helper: the P4Info helper
    :param ingress_sw: the ingress switch connection
    :param egress_sw: the egress switch connection
    :param tunnel_id: the specified tunnel ID
    :param dst_eth_addr: the destination IP to match in the ingress rule
    :param dst_ip_addr: the destination Ethernet address to write in the
                        egress rule
    """
    # 1) Tunnel Ingress Rule
    table_entry = p4info_helper.buildTableEntry(
        table_name="MyIngress.ipv4_lpm",
        match_fields={
            "hdr.ipv4.dstAddr": (dst_ip_addr, 32)
        },
        action_name="MyIngress.myTunnel_ingress",
        action_params={
            "dst_id": tunnel_id,
        })
    ingress_sw.WriteTableEntry(table_entry)
    print("Installed ingress tunnel rule on %s" % ingress_sw.name)

    # 2) Tunnel Transit Rule
    # The rule will need to be added to the myTunnel_exact table and match on
    # the tunnel ID (hdr.myTunnel.dst_id). Traffic will need to be forwarded
    # using the myTunnel_forward action on the port connected to the next switch.
    #
    # For our simple topology, switch 1 and switch 2 are connected using a
    # link attached to port 2 on both switches. We have defined a variable at
    # the top of the file, SWITCH_TO_SWITCH_PORT, that you can use as the output
    # port for this action.
    #
    # We will only need a transit rule on the ingress switch because we are
    # using a simple topology. In general, you'll need on transit rule for
    # each switch in the path (except the last switch, which has the egress rule),
    # and you will need to select the port dynamically for each switch based on
    # your topology.

    # TODO build the transit rule
    # TODO install the transit rule on the ingress switch
    table_entry = p4info_helper.buildTableEntry(
        table_name="MyIngress.myTunnel_exact",
        match_fields={
            "hdr.myTunnel.dst_id": tunnel_id
        },
        action_name="MyIngress.myTunnel_forward",
        action_params={
            "port": SWITCH_TO_SWITCH_PORT
        })
    ingress_sw.WriteTableEntry(table_entry)
    print("Installed transit tunnel rule on %s" % ingress_sw.name)

    # 3) Tunnel Egress Rule
    # For our simple topology, the host will always be located on the
    # SWITCH_TO_HOST_PORT (port 1).
    # In general, you will need to keep track of which port the host is
    # connected to.
    table_entry = p4info_helper.buildTableEntry(
        table_name="MyIngress.myTunnel_exact",
        match_fields={
            "hdr.myTunnel.dst_id": tunnel_id
        },
        action_name="MyIngress.myTunnel_egress",
        action_params={
            "dstAddr": dst_eth_addr,
            "port": SWITCH_TO_HOST_PORT
        })
    egress_sw.WriteTableEntry(table_entry)
    print("Installed egress tunnel rule on %s" % egress_sw.name)

def readTableRules(p4info_helper, sw):
    """
    Reads the table entries from all tables on the switch.
    :param p4info_helper: the P4Info helper
    :param sw: the switch connection
    """
    print('\n----- Reading tables rules for %s -----' % sw.name)
    for response in sw.ReadTableEntries():
        for entity in response.entities:
            entry = entity.table_entry
            # TODO For extra credit, you can use the p4info_helper to translate
            #      the IDs in the entry to names
            table_name = p4info_helper.get_tables_name(entry.table_id)
            print('%s: ' % table_name, end=' ')
            for m in entry.match:
                print(p4info_helper.get_match_field_name(table_name, m.field_id), end=' ')
                print('%r' % (p4info_helper.get_match_field_value(m),), end=' ')
            action = entry.action.action
            action_name = p4info_helper.get_actions_name(action.action_id)
            print('->', action_name, end=' ')
            for p in action.params:
                print(p4info_helper.get_action_param_name(action_name, p.param_id), end=' ')
                print('%r' % p.value, end=' ')
            print()

ingress_sw.WriteTableEntry(table_entry)
print("Installed transit tunnel rule on %s" % ingress_sw.name)

# Read table entries from s1
readTableRules(p4info_helper, s1)
```

Since this is quite a tedious work, a MAKEFILE has been put in place in this repository so that you can test the code by only providing the P4 code, the switch descriptive json files and a the network topology to be tested inscribed in a json file.

The process for testing your code would begin by moving your files to the right place.

```bash
$ git clone https://github.com/torressantiago/TSNOverP4.git
$ mv <your p4 code> EthernetSwitch.p4
$ mv <your json model> s#.json # Change the "#" by the switch number. It should start at 1 and increment each time by 1.
$ cp <your p4 code> /<the root directory where the repo was cloned>/TSNOverP4/EthernetSwitch/
$ cp s#.json /<the root directory where the repo was cloned>/TSNOverP4/EthernetSwitch/pod-topo/
```
Now it is important to define the mininet topology in order for the API to launch the correct network. For this modify the `topology.json` file found under `TSNOverP4/EthernetSwitch/pod-topo/` so that it matches the desired network.

Finally, you can compile and run your code in the following manner:
```bash
$ cd /<the root directory where the repo was cloned>/TSNOverP4/EthernetSwitch/
$ make run
```

Now, a mininet CLI will take over the terminal. From there, you should be able to launch the hosts terminals.

```bash
mininet> xterm h1
mininet> xterm h3
```

Where in h1's terminal a raw socket can be used to send information with and without the VLAN TAG. On the other side of the switch, at h3, Wireshark can be used to analyze if the switch is indeed dropping or switching the frames in the way specified by the state machine.

A raw socket implementation in python is proposed below.
```python
#!/usr/bin/python2
from socket import socket, AF_PACKET, SOCK_RAW
import sys
# Source and destination address configuration
if len(sys.argv) > 1:
    if sys.argv[1] == "correct":
        # H1 - H3
        src_addr="\x08\x00\x00\x00\x01\x11"
        dst_addr="\x08\x00\x00\x00\x03\x33"

        # 0x8100 = VLAN
        ethertype="\x81\x00"

    elif sys.argv[1] == "incorrect_ethertype":
        # H1 - H3
        src_addr="\x08\x00\x00\x00\x01\x11"
        dst_addr="\x08\x00\x00\x00\x03\x33"

        # 0x0800 = IPv4
        ethertype="\x08\x00"

    elif sys.argv[1] == "incorrect_dst_addr":
        # H1 - H3
        src_addr="\x08\x00\x00\x00\x01\x11"
        dst_addr="\x08\x00\x00\x00\x04\x44"

        # 0x0800 = IPv4
        ethertype="\x81\x00"

    elif sys.argv[1] == "incorrect_src_addr":
        # H1 - H3
        src_addr="\x08\x00\x00\x00\x04\x44"
        dst_addr="\x08\x00\x00\x00\x03\x33"

        # 0x0800 = IPv4
        ethertype="\x81\x00"

    elif sys.argv[1] == "help":
        print("correct - sends correct source @, destination @ and ethertype. \
            \nincorrect_etherype - sends incorrect ethertype, but correct source and destination @. \
            \nincorrect_dst_addr - sends incorrect destination @, but correct source address and ethertype. \
            \nincorrect_src_addr - sends incorrect source @, but correct destination @ and ethertype.")
        sys.exit()

    else:
        # H1 - H3
        src_addr="\x08\x00\x00\x00\x01\x11"
        dst_addr="\x08\x00\x00\x00\x03\x33"

        # 0x8100 = VLAN
        ethertype="\x81\x00"

else:
    # H1 - H3
    src_addr="\x08\x00\x00\x00\x01\x11"
    dst_addr="\x08\x00\x00\x00\x03\x33"

    # 0x8100 = VLAN
    ethertype="\x81\x00"

# raw socket on eth0
s = socket(AF_PACKET, SOCK_RAW)
s.bind(("eth0", 0))

# payload = string of 1000 '*'
payload=("*"*1000)

# no checksum = 0x00000000
checksum="\x00\x00\x00\x00"



frame = dst_addr+src_addr+ethertype+payload+checksum
print(dst_addr,src_addr,ethertype,payload,checksum)

s.send(frame)

s.close()
```
This script takes as argument five possible strings: "correct", that will send an ethernet frame with VLAN TAG as ethertype, "incorrect_ethertype" that sends incorrect ethertype, but correct source and destination address, "incorrect_dst_addr" that sends incorrect destination address, but correct source address and ethertype, "incorrect_src_addr" that sends incorrect source address, but correct destination addres and ethertype and "help" which describes the different possible arguments. 