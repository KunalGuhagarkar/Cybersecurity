# ARP (Address Resolution Protocol)

**Resources:** [ARP-Wikipedia](https://en.wikipedia.org/wiki/Address_Resolution_Protocol) [What is Address Resolution Protocol?](https://www.fortinet.com/resources/cyberglossary/what-is-arp)

**YouTube:** [ARP Explained - Address Resolution Protocol](https://www.youtube.com/watch?v=cn8Zxh9bPio)

## What is ARP?

The Address Resolution Protocol (ARP) is a communication protocol for discovering the link layer address, such as a MAC address, associated with an internet layer address, typically an IPv4 address.

ARP enables a host to send, for example, an IPv4 packet to another node in the local network by providing a protocol to get the MAC address associated with an IP address. The host broadcasts a request containing the target node's IP address, and the node with that IP address replies with its MAC address.

This mapping procedure is important because the lengths of the IP and MAC addresses differ, and a translation is needed so that the systems can recognize one another. The most used IP today is IP version 4 (IPv4). An IP address is 32 bits long. However, MAC addresses are 48 bits long. ARP translates the 32-bit address to 48 and vice versa.

The MAC address is also known as the data link layer, which establishes and terminates a connection between two physically connected devices so that data transfer can take place. The IP address is also referred to as the network layer or the layer responsible for forwarding packets of data through different routers. ARP works between these layers.

![what-is-arp](../assets/what-is-arp.png)

## What does ARP do and how does it work?

When a new computer joins a local area network (LAN), it will receive a unique IP address to use for identification and communication.

Packets of data arrive at a gateway, destined for a particular host machine. The gateway, or the piece of hardware on a network that allows data to flow from one network to another, asks the ARP program to find a MAC address that matches the IP address. The ARP cache keeps a list of each IP address and its matching MAC address. The ARP cache is dynamic, but users on a network can also configure a static ARP table containing IP addresses and MAC addresses.

ARP caches are kept on all operating systems in an IPv4 Ethernet network. Every time a device requests a MAC address to send data to another device connected to the LAN, the device verifies its ARP cache to see if the IP-to-MAC-address connection has already been completed. If it exists, then a new request is unnecessary. However, if the translation has not yet been carried out, then the request for network addresses is sent, and ARP is performed.

An ARP cache size is limited by design, and addresses tend to stay in the cache for only a few minutes. It is purged regularly to free up space. This design is also intended for privacy and security to prevent IP addresses from being stolen or spoofed by cyberattackers. While MAC addresses are fixed, IP addresses are constantly updated.

In the purging process, unutilized addresses are deleted; so is any data related to unsuccessful attempts to communicate with computers not connected to the network or that are not even powered on.

![ARP-implementation](../assets/ARP-implementation.png)

## What is ARP in networking useful for?

ARP is necessary because the software address (IP address) of the host or computer connected to the network needs to be translated to a hardware address (MAC address). Without ARP, a host would not be able to figure out the hardware address of another host. The LAN keeps a table or directory that maps IP addresses to MAC addresses of the different devices, including both endpoints and routers on that network.

This table or directory is not maintained by users or even by IT administrators. Instead, the ARP protocol creates entries on the fly. If a user's device does not know the hardware address of the destination host, the device will send a message to every host on the network asking for this address. When the proper destination host learns of the request, it will reply back with its hardware address, which will then be stored in the ARP directory or table.

If ARP is not supported, manual entries can be made to this directory.

## What is address resolution protocol's relationship with DHCP and DNS? How do they differ?

As mentioned previously, IP addresses, by design, are changed constantly for the simple reason that doing so gives users security and privacy. However changes on IP addresses should not be completely random. There should be rules that allocate an IP address from a defined range of numbers available in a specific network. This helps prevent issues, such as two computers receiving the same IP address. The rules are known as DHCP or dynamic host configuration protocol.

IP addresses as identities for computers are important because they are needed to perform an internet search. When users search for a domain name or uniform resource locator (URL), they use an alphabetical name. Computers, on the other hand, use the numerical IP address to associate the domain name with a server. To connect the two, a domain name system (DNS) server is used to translate an IP address from a confusing string of numbers into a more readable, easily understandable domain name, and vice versa.

## Key Types of ARP

### Proxy ARP

Proxy ARP is a technique by which a proxy device on a given network answers the ARP request for an IP address that is not on that network. The proxy is aware of the location of the traffic's destination and offers its own MAC address as the destination.

### Gratuitous ARP

Gratuitous ARP is almost like an administrative procedure, carried out as a way for a host on a network to simply announce or update its IP-to-MAC address. Gratuitous ARP is not prompted by an ARP request to translate an IP address to a MAC address.

### Reverse ARP (RARP)

Host machines that do not know their own IP address can use the reverse address resolution protocol (RARP) for discovery.

### Inverse ARP (IARP)

Whereas ARP uses an IP address to find a MAC address, IARP uses a MAC address to find an IP address.

## Benefits and Drawbacks of using ARP in network communication

### Benefits of ARP in enhancing network performance

- **Seamless communication:** Maps IP addresses to MAC addresses so local devices can talk directly.
- **Better performance:** Caches mappings to avoid repeated broadcast traffic and cut network congestion.
- **Security visibility:** Spotting odd ARP activity—like duplicate replies—helps catch ARP spoofing early.
- **Easy scaling:** Maps IPs and MACs automatically when new devices join, with no manual setup.
- **Faster troubleshooting:** Checking the ARP cache quickly shows broken or wrong device mappings.

### Challenges associated with ARP use

- **ARP Spoofing Risk:** Attackers can send fake ARP replies to impersonate trusted devices and intercept, drop, or alter traffic.
- **Excessive Broadcast Traffic:** ARP broadcasts requests to all devices in a subnet, which can add overhead and slow down large networks.
- **No Built-In Authentication:** Devices accept ARP replies without verifying whether the sender actually owns the IP or MAC address, enabling man-in-the-middle attacks.
- **Limited Security Controls:** Standard ARP has no built-in way to detect or block malicious or duplicate ARP packets on its own.
- **Unauthorized Access Exposure:** Rogue or unverified devices can respond to ARP requests and divert sensitive traffic toward themselves.

## Dangers of ARP Spoofing

ARP spoofing (also called **ARP poison routing** or **ARP cache poisoning**) happens when an attacker sends spoofed ARP messages on a local network (LAN) to link their own MAC address with a legitimate device's IP address. Traffic meant for that legitimate device goes to the attacker instead, letting the attacker eavesdrop, redirect traffic, or launch follow-on attacks.

### Attacks Enabled by ARP Spoofing

- **Man-in-the-Middle (MITM) Attacks:** The attacker sits between two communicating devices to intercept, read, relay, or modify data—such as credentials, account numbers, or messages—without either side noticing.

- **Denial-of-Service (DoS) Attacks:** By poisoning ARP caches with invalid or unreachable mappings, or redirecting traffic away from a target, an attacker can disrupt or block access to network hosts and services (larger-scale floods are known as **DDoS** attacks).

- **Session Hijacking:** Intercepting unencrypted session traffic allows an attacker to capture a user's session ID (often stored in a browser cookie) and take over an active authenticated session.


## Best Practices for ARP Attack Prevention

- **Use Static ARP in Critical Zones:** Pin fixed IP-to-MAC mappings on high-security hosts or servers to block spoofed replies—best for small, sensitive segments rather than large networks.

- **Enable Dynamic ARP Inspection (DAI):** Configure switches to check ARP packets against DHCP snooping bindings and static rules, dropping forged ARP traffic and rate-limiting ARP floods.

- **Enforce Switch Port Security:** Limit allowed MAC addresses per switch port on access ports to stop unauthorized devices or multi-MAC spoofing attempts.

- **Tighten Physical and Network Access:** Lock down physical ports and use **802.1X** network access control so untrusted devices cannot join the local subnet easily.

- **Encrypt Traffic End-to-End:** Use **TLS/HTTPS** and **VPNs** so intercepted packets remain unreadable even if an attacker positions themselves on the local link.

