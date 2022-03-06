# Introduction
[Traffic Control](https://man7.org/linux/man-pages/man8/tc.8.html) is a Linux package programmed to operate on the application layer. Although tc comes with a wide array of implementations in terms of QoS implementation, in this application note we will be focusing on the TSN aspects of it. For the test bed, three computers running Linux are deployed in the following configuration:
<p align="center">
  <img 
    width="300"
    height="300"
    src="https://raw.githubusercontent.com/torressantiago/TSNOverP4/90f99b441ba0eb1b18dd8ac0b59e3d3e8ea227ce/Doc/tcnet.svg"
  >
</p>

In the picture above the computer acting as a switch will be configured as a bridge so that it can have switch functionalities on the ports included in the bridged network interface. In the original setup an Intel I210 based NIC but can be setup on any NIC that has at least 8 queues available. A quick way to check if the NIC available is compatible with this implementation is to use ethtool.
```
# ethtool -l eth0 # enp2s0f1 is the interface on br0 that is connected to Host2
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
You could run into a configuration where some of the queues are already in use. Then you would have to check if those queues can be remapped or are preset to rx and tx, in which case you would be out of luck.

If the card allows the use of at least 8 queues, the next step is to configure said queues to behave 