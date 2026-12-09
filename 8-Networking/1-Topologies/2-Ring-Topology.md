# Ring Topology

**Resource:** [What is Ring Topology](https://www.lenovo.com/gb/en/glossary/what-is-ring-topology/?orgRef=https%253A%252F%252Froadmap.sh%252F)

**YouTube:** [Network Topologies - Ring](https://www.youtube.com/watch?v=hjeDN2xnc50)

![Ring-Topology](../../assets/ring-topology.png)

## What is ring topology?

Ring topology is a type of network configuration where devices are connected in a circular manner, forming a closed loop. In this setup, each device is connected to exactly two other devices, creating a continuous pathway for data transmission. This means that data travels in only one direction around the ring, passing through each device until it reaches its destination.

## How does ring topology work?

In a ring topology, data is transmitted from one device to the next in a sequential manner. When you send data from your device, it travels to the next device in the ring, and that device passes it along to the next device until it reaches the intended recipient. Each device in the ring acts as a repeater, regenerating and retransmitting the data, ensuring that it continues to flow around the ring.

## Advantages

One advantage of a ring topology is that it provides equal access to all devices on the network. Since data travels in a circular path, each device has an equal opportunity to send and receive data. Additionally, ring networks can handle high data loads more efficiently because each device has dedicated time slots to transmit data, reducing the chances of collisions.

## Steps Involved in transmitting data in ring topology

When you want to transmit data in a ring topology, the following steps typically occur:

You initiate the data transmission from your device.

The data travels to the next device in the ring, using the established pathway.

- Each device along the ring receives the data and checks if it is the intended recipient.

- If the device is not the recipient, it continues passing the data to the next device.

- When the data reaches the intended recipient, it is processed accordingly.

## Concept of Token Passing in Ring topology

Token passing is a mechanism used in some ring networks to regulate data transmission. In a token-passing system, a special control message called a "token" circulates around the ring. Only the device that possesses the token has the right to transmit data. When you want to send data in such a system, you wait for the token to arrive at your device. Once you have the token, you can attach your data and send it to the next device, which then becomes the new token holder.

## What happens when a device in the ring topology fails?

If a device in the ring fails, it can disrupt the entire network. In such cases, the data transmission is interrupted, and the network becomes inaccessible. 

However, some ring topologies employ fault tolerance mechanisms to handle device failures. 

For example, dual-ring configurations create a redundant pathway, allowing data to flow in the opposite direction if one ring is broken. Alternatively, backup connections can be established to bypass the failed device and maintain network connectivity.

## Is is used in modern networks?

Ring topology is not as commonly used in modern networks compared to other topologies like Ethernet. Ethernet networks, which typically use a star topology, have become the de facto standard for wired local area networks (LANs) due to their simplicity, scalability, and cost-effectiveness. However, some legacy networks may still use ring topology, and it can be found in specialized applications or certain industrial environments where its unique characteristics are beneficial.

## Data flow in Ring topology

In a ring topology network, data flows in a unidirectional manner. 

Each device in the ring receives data from the previous device and transmits it to the next device until it reaches the intended recipient. 

This sequential data flow ensures that each device has an opportunity to receive and transmit data. However, it's important to note that data collisions can still occur if two devices attempt to transmit simultaneously.

