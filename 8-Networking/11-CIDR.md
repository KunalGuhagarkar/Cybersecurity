# CIDR

**Resource:** [What is CIDR?](https://aws.amazon.com/what-is/cidr/)

**YouTube:** [What is network CIDR notation?](https://www.youtube.com/watch?v=tpa9QSiiiUo)

## What is CIDR?

Classless Inter-Domain Routing (CIDR) is an IP address allocation method that improves data routing efficiency on the Internet. Every machine, server, and end-user device that connects to the internet can have a unique number, called an IP address, associated with it. Devices find and communicate with one another by using these IP addresses.

Organizations use CIDR to allocate IP addresses flexibly and efficiently in their networks.


## What are the different IP Addresses formats?

An IP address has two parts:

-  The network address is a series of numerical digits pointing to the network's unique identifier

-  The host address is a series of numbers indicating the host or individual device identifier on the network

![Network-Host-IPv4](../assets/network-host.png)

Until the early 1990s, IP addresses were allocated using the classful addressing system. The total length of the address was fixed, as were the numbers of bits allocated to the network and host portions.

### Classful Addresses

An IPv4 address consists of 32 bits. Each string of numbers separated by the period consists of 8 bits, represented as 0 to 255. Organizations could be assigned an address from three classes of IPv4 addresses. 

#### Class A

A Class A IPv4 address has 8 network prefix bits. For example, consider 44.0.0.1, where 44 is the network address, and 0.0.1 is the host address.

#### Class B

A Class B IPv4 address has 16 network prefix bits. For example, consider 128.16.0.2, where 128.16 is the network address, and 0.2 is the host address.

#### Class C

A Class C IPv4 address has 24 network prefix bits. For instance, consider 192.168.1.100, where 192.168.1 is the network address, and 100 is the host address. 


### Classless Addresses

Classless addresses, also known as Classless Inter-Domain Routing (CIDR) addresses, use variable length subnet masking (VLSM) to alter the ratio between the network and host address bits in an IP address. A subnet mask is a set of identifiers that returns the network address’s value from the IP address by turning the host address into zeroes. 

A VLSM sequence allows network administrators to break down an IP address space into subnets of various sizes. Each subnet can have a flexible host count and a limited number of IP addresses. A CIDR IP address appends a suffix value stating the number of network address prefix bits to a normal IP address.

For example, 192.0.2.0/24 is an IPv4 CIDR address where the first 24 bits, or 192.0.2.0, are the network address.


### What are the limitations of classful IP addressing that CIDR overcomes?

#### Inflexible IP addressing

In a classful addressing system, each class supported a fixed number of devices:

- Class A supported 16,777,214 hosts
- Class B supported 65,534 hosts
- Class C supported 254 hosts

2 are reserved for network id and broadcast id

The classful arrangement was inefficient when allocating IP addresses and led to a waste of IP address space.

For example, an organization with 300 devices couldn’t have used a Class C IP address, which only permitted 254 devices. So, the organization would’ve been forced to apply for a Class B IP address, which provided 65,534 unique host addresses. However, only 300 devices would’ve been connected, which would’ve left 65,234 unused IP address spaces.

#### Limitations in network design

Classful IPs limited your ability to combine networks as required. For example, these IP addresses belong to different class C networks in the classful architecture: 

- 192.168.1.0
- 192.168.0.0

As a network administrator, you couldn’t combine both networks because the class C subnet mask was fixed as 255.255.255.0. 


## How does CIDR Work?

Classless Inter-Domain Routing (CIDR) allows network routers to route data packets to the respective device based on the indicated subnet. Instead of classifying the IP address based on classes, routers retrieve the network and host address as specified by the CIDR suffix.

### CIDR blocks

A CIDR block is a collection of IP addresses that share the same network prefix and number of bits. A large block consists of more IP addresses and a small suffix.

The Internet Assigned Numbers Authority (IANA) assigns large CIDR blocks to regional internet registries (RIR). Then, the RIR assigns smaller blocks to local internet registries (LIR), which then assign them to organizations. Meanwhile, private users apply for CIDR blocks from their internet service providers.

![VPC_Image2](../assets/VPC_Image2.png)

### CIDR notation

CIDR notation represents an IP address and a suffix that indicates network identifier bits in a specified format. For example, you could express 192.168.0.0 with a 22-bit network identifier as 192.168.0.0/22.


## How is CIDR used IPv6?

IPv6 is a networking addressing system designed to replace IPv4. IPv6 uses a 128-bit unique identifier, which allows it to hold more IP addresses than IPv4.

An IPv6 address consists of 8 colon-separated hexadecimal values. IPv6 allows a much larger address space to accommodate the increasing number of devices that are connecting to the Internet today.

Under Classless Inter-Domain Routing (CIDR), IPv6 addresses can be aggregated with prefixes of arbitrary bit length, similar to IPv4 addresses. For example, 2001:0db8::/32 is an IPv6 CIDR address, with the first 32 bits, or 2001:db8, as the network address.

