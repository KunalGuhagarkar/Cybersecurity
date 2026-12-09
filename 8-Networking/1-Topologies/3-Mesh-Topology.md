# Mesh Topology

**Resource:** [What is Mesh Topology](https://www.computerhope.com/jargon/m/mesh.htm) [Mesh Topology Explained](https://www.lenovo.com/gb/en/glossary/mesh-topology/?orgRef=https%253A%252F%252Froadmap.sh%252F)

A mesh topology is a network setup where each computer and network device is interconnected with one another. This topology setup allows most transmissions to be distributed even if one of the connections goes down. It is a topology commonly used for wireless networks. Below is a visual example of a simple computer setup on a network using a mesh topology.

![Mesh-topology](../../assets/mesh-topology.png)

## Different types of mesh topology
There are two forms of this topology: full mesh and a partially-connected mesh.

1. In a full mesh topology, every computer in the network has a connection to each of the other computers in that network. The number of connections in this network can be calculated using the following formula (n is the number of computers in the network): n(n-1)/2

2. In a partially-connected mesh topology, at least two of the computers in the network have connections to multiple other computers in that network. It is an inexpensive way to implement redundancy in a network. If one of the primary computers or connections in the network fails, the rest of the network continues to operate normally.

## Advantages of Mesh Topology

- Manages high amounts of traffic, because multiple devices can transmit data simultaneously.

- A failure of one device does not cause a break in the network or transmission of data.

- Adding additional devices does not disrupt data transmission between other devices.

## Disadvantages of Mesh Topology

- The cost to implement is higher than other network topologies, making it a less desirable option.

- Building and maintaining the topology is difficult and time consuming.

- The chance of redundant connections is high, which adds to the high costs and potential for reduced efficiency.

## What are the considerations when designing a mesh network?

When designing a mesh network, several considerations should be taken into account. 

First, you need to evaluate the communication requirements of the devices within the network and determine the appropriate type of mesh topology to use. Consider factors such as the number of devices, their locations, and the desired level of redundancy.

Next, you should assess the scalability of the network and plan for future growth. Ensure that the network can accommodate additional devices without significant disruptions or performance degradation.

It is also crucial to consider the bandwidth and throughput requirements of the network. Evaluate the data traffic patterns and ensure that the network infrastructure can handle the expected load and provide efficient data transmission.

## How does a mesh network handle network congestion?

A mesh network handles network congestion by dynamically adapting its routing paths and managing the flow of data. When congestion occurs in a mesh network, devices and routing algorithms work together to alleviate the congestion and maintain optimal data transmission.

## Can mesh network be secured against unauthorised access?

**Encryption:** Implement robust encryption protocols, such as WiFi protected access 2 (WPA2) or WiFi protected access 3 (WPA3), to encrypt the data transmitted over the network. Encryption prevents unauthorized users from intercepting and understanding the data.
               
**Authentication:** Implement strong authentication mechanisms to ensure that only authorized devices can join the network. This can include methods like pre-shared keys (PSK), digital certificates, or enterprise authentication protocols.
               
**Access control:** Utilize access control mechanisms to restrict network access based on user roles or device identities. This can be achieved through network access control lists access control list (ACLs) or media access control (MAC) address filtering, allowing only authorized devices to connect to the network.