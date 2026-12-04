# Subnet Mask

**Resource:** [What Is a Subnet Mask? Definition, Working, and Benefits](https://www.spiceworks.com/networking/what-is-subnet-mask/)

**YouTube:** [Subnet Mask - Explained](https://www.youtube.com/watch?v=s_Ntt6eTn94)

## What is a Subnet Mask?

A subnet mask is defined as a 32-bit address that segregates an IP address into network bits that identify the network and host bits that identify the host device operating on that network. It encapsulates a range of IP addresses that a subnet can use, wherein the subnet refers to a smaller network within a more extensive network.

Technically, subnet masks are used internally within a network. Routing devices or switchesOpens a new window rely on subnet masks to route data packets to suitable destinations. Data packets that traverse over the internet or any network do not indicate the subnet mask but only reveal the IP address of the destination. However, the routers match this destination IP address to the data packet’s subnet mask to deliver the data packet to the right place.

### Analogy

Suppose a user named ‘Davis’ writes a letter to his friend ‘Tom’. Davis sends this letter to Tom’s office rather than his residence. Tom’s place of employment is a large enterprise with several co-located departments. The administrative team at Tom’s office sorts the mail by department rather than by employee name to ensure that the correspondence isn’t missed and there is no confusion in the process. On receiving Davis’s letter, the team identifies that Tom works in the HR department. As a result, the letter is sent to the HR department instead of Tom. The HR department then hands the letter over to Tom.

In the above example, Tom represents an IP address while the HR department serves as a subnet mask. Since the letter was matched to Tom’s department in the initial stages, Davis’s mail was quickly sorted into a group of potential recipients. Without this initial sorting, the administrative team would have to invest more time in looking for the exact location of Tom’s desk, which could have been in any corner of the enterprise building.

### Real Example

A data packet addresses the IP address 192.0.4.16, representing a class C network. Since the IP address is split into a network and host address, here, in a class C network, the network portion is represented by ‘192.0.4’. Thus, the network routers deliver the data packet to the network identified by 192.0.4.

Upon arrival at the right network, the router within the network then consults the routing table for forwarding the packet further. It uses the data packet’s subnet mask of 255.255.255.0 to perform some binary mathematics, observe the device address ‘16’, and thereby calculate which subnet it should forward the data packet to. On determining the target subnet, it sends the packet to the router that is responsible for delivering data packets within that very subnet. As such, the data packet is eventually delivered to the destination IP address of 192.0.4.16.


## Representation of Subnet Mask

Subnetting is a process that logically partitions an IP network into multiple subnets. Such network subdivision allows better usage of IPv4 addresses and makes the network’s data routing more secure and efficient.

When a new device connects to a network, an IP address is assigned to. Here, the IP address (IPv4) refers to a 32-bit numeric address that has four numbers separated by periods, and each group of numbers within a block is referred to as an octet. The number in each octet ranges from 0 to 255. In such IP addresses, the network and host portions become indistinguishable without the subnet mask.

### Example

The IP address for a device may be:

192.168.123.132
11000000. 10101000. 01111011. 10000100

The subnet mask for the IP network above:

255.255.255.0
11111111. 11111111. 11111111. 00000000

Subnet masks are vital to the process of subnetting. With minor adjustments in the subnet mask, you can assign the available IP addresses within a network. For example, a household home network has a standard subnet mask of 255.255.255.0. This implies using 254 usable IP addresses within the defined network. In simple words, One can connect up to 254 internet-enabled devices such as phones, computers, IoT gadgetsOpens a new window , and others to the home network to access the internet.

Moreover, when a device on a network observes the network and host bits on another device’s IP address, it can determine whether the other device is on the same home/business network or online on another network. Thus, devices rely on subnet masks to provide the necessary information to communicate with other devices on the same or outside networks.


## How Does Subnetting Work?

Subnetting is key to creating fast and efficient computer networks. As businesses worldwide continue to grow, efficient network organization and management are crucial for large firms that intend to expand technologically. Complex networks turn into resilient ones when the traffic has efficient routes to traverse over the network. Without adequate data paths, all network traffic would travel haphazardly over all possible routes, causing traffic congestion and bottlenecks that would degrade the network’s performance.

Subnets allow network traffic to pass through a minimum number of routers so that data packets only need to traverse a shorter distance by following mini-routes to reach the target destination within a more extensive network.

IP addresses act as an identity for the hardware devices on a network. You can locate a particular device if these IP addresses are organized logically and understandably. That’s where subnetting comes into the picture. It not only helps in localizing network equipment but also aids in maintaining efficiency and order across the network.

As computer networks have thousands of interconnected devices, the corresponding IP addresses of all such devices can, in turn, create complex routes for the network traffic to traverse. However, with subnetting, the usage of IP addresses is limited to a few devices. Network engineers can thereby sort data by creating sub-networks, ensuring that the traffic reaches the right place without touching every part of the complex network’s complex routers. As such, the task of engineers is to match each IP address to the corresponding subnet mask.

A subnet mask is like an IP address that identifies the network and host parts within the original IP address. This identification helps establish specific routes for sending the data to a particular destination. Thus, the subnet mask serves as a tool that the network routersOpens a new window  use to match the data packet’s IP address with the destination’s sub-network.


## Significance of Subnetting

IP addresses are divided into classes used by class A networks, class B networks, and class C networks.

Class D and E networks also exist; however, they serve other purposes. For example, class D networks are suitable for multicasting tasks, while class E networks are used in the research and development sector.

The table below reveals the different network classes, their subnet masks, address range, and the number of hosts that they support.

![Class-A-Class-B-and-Class-C-Ranges](../assets/Class-A-Class-B-and-Class-C-Ranges.png)

In general scenarios, IP addresses are sufficient for network routers to direct traffic to the correct network. However, when you consider class A networks, it involves millions of connected devices. Routing data traffic to the correct destination can become a time-intensive task as the number of devices increases. This is where subnetting proves to be beneficial. It allows only a certain range of devices within a sub-network to use specific IP addresses.


## Benefits of Subnetting

### Less traffic, faster routing:

Instead of broadcast messages hitting every device at once, smaller subnets shrink the broadcast zone—like splitting 60 people on one noisy call into 12 smaller breakout rooms. Less noise means less congestion and faster traffic.

### Better security:

If an attacker breaks into one subnet, the damage stays contained there instead of exposing the whole network. Admins can also apply traffic rules (like ACLs and QoS) per subnet to block unwanted access and prioritize important apps.

### Saves IPv4 addresses:

Because IPv4 addresses are limited, subnetting helps stretch available IP blocks by giving each group only the addresses it actually needs rather than wasting large blocks.