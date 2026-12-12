# DMZ (Demilitarized Zone)

**Resource:** [DMZ Networks](https://www.fortinet.com/resources/cyberglossary/what-is-dmz)

**YouTube:** [DMZ Explained | Demilitarised Zone](https://www.youtube.com/watch?v=48QZfBeU4ps)


## What is a DMZ Network?

A DMZ  or demilitarized zone is a perimeter network that protects and adds an extra layer of security to an organization’s internal local-area network from untrusted traffic.

The end goal of a demilitarized zone network is to allow an organization to access untrusted networks, such as the internet, while ensuring its private network or LAN remains secure. Organizations typically store external-facing services and resources, as well as servers for the Domain Name System (DNS), File Transfer Protocol (FTP), mail, proxy, Voice over Internet Protocol (VoIP), and web servers, in the DMZ.

These servers and resources are isolated and given limited access to the LAN to ensure they can be accessed via the internet but the internal LAN cannot. As a result, a DMZ approach makes it more difficult for a hacker to gain direct access to an organization’s data and internal servers via the internet. A company can minimize the vulnerabilities of its Local Area Network, creating an environment safe from threats while also ensuring employees can communicate efficiently and share information directly via a safe connection.


## DMZ Network Implementation?

### Before DMZ
![Before-DMZ](../assets/before-dmz.png)

### How Hacker can Exploit before DMZ
![Hacker-before-dmz](../assets/Hacker-before-dmz.png)

### DMZ Solution
![DMZ-diagram](../assets/dmz-diagram.png)

### Hacker After DMZ Solution:
![Hacker-after-dmz](../assets/Hacker-after-dmz.png)

### How smaller DMZ (with less traffic and for smaller businesses) operate
![smaller-dmz](../assets/smaller-dmz.png)


## How DMZ network works?

Businesses with a public website that customers use must make their web server accessible to the internet. To protect the corporate local area network, the web server is installed on a separate computer from internal resources. The DMZ enables communication between protected business resources, like internal databases, and qualified traffic from the Internet.

A DMZ network provides a buffer between the internet and an organization’s private network. The DMZ is isolated by a security gateway, such as a firewall, that filters traffic between the DMZ and a LAN. The default DMZ server is protected by another security gateway that filters traffic coming in from external networks.

It is ideally located between two firewalls, and the DMZ firewall setup ensures incoming network packets are observed by a firewall—or other security tools—before they make it through to the servers hosted in the DMZ. This means that even if a sophisticated attacker is able to get past the first firewall, they must also access the hardened services in the DMZ before they can do damage to a business.

If an attacker is able to penetrate the external firewall and compromise a system in the DMZ, they then also have to get past an internal firewall before gaining access to sensitive corporate data. A highly skilled bad actor may well be able to breach a secure DMZ, but the resources within it should sound alarms that provide plenty of warning that a breach is in progress.

Organizations that need to comply with regulations, such as the Health Insurance Portability and Accountability Act (HIPAA), will sometimes install a proxy server in the DMZ. This enables them to simplify the monitoring and recording of user activity, centralize web content filtering, and ensure employees use the system to gain access to the internet.


## Benefits of using DMZ

The main benefit of a DMZ is to provide an internal network with an advanced security layer by restricting access to sensitive data and servers. 

A DMZ enables website visitors to obtain certain services while providing a buffer between them and the organization’s private network. 

As a result, the DMZ also offers additional security benefits, such as:

- **Enabling access control:** Lets outside users reach public services (like websites or email) while keeping the private network separated. A proxy server can also route, watch, and log traffic in one place.

- **Preventing network reconnaissance:** Hides the private network behind firewalls so attackers cannot easily map or scan internal systems. Even if a DMZ server is hacked, the internal firewall blocks direct reach into the private network.

- **Blocking IP spoofing:** Helps catch and stop attackers who fake a trusted IP address to pretend they are an approved user, while separating public traffic from internal systems.

### Services of DMZ include:

1. DNS servers
2. FTP servers
3. Mail servers
4. Proxy servers
5. Web servers


## DMZ design and architecture

A DMZ is a “wide-open network," but there are several design and architecture approaches that protect it. A DMZ can be designed in several ways, from a single-firewall approach to having dual and multiple firewalls. The majority of modern DMZ architectures use dual firewalls that can be expanded to develop more complex systems.

1. **Single firewall:** A DMZ with a single-firewall design requires three or more network interfaces. The first is the external network, which connects the public internet connection to the firewall. The second forms the internal network, while the third is connected to the DMZ. Various rules monitor and control traffic that is allowed to access the DMZ and limit connectivity to the internal network.

![smaller-dmz](../assets/smaller-dmz.png)


2. **Dual firewall:** Deploying two firewalls with a DMZ between them is generally a more secure option. The first firewall only allows external traffic to the DMZ, and the second only allows traffic that goes from the DMZ into the internal network. An attacker would have to compromise both firewalls to gain access to an organization’s LAN.

![DMZ-diagram](../assets/dmz-diagram.png)

Organizations can also fine-tune security controls for various network segments. This means that an intrusion detection system (IDS) or intrusion prevention system (IPS) within a DMZ could be configured to block any traffic other than Hypertext Transfer Protocol Secure (HTTPS) requests to the Transmission Control Protocol (TCP) port 443.


## Importance of DMZ network

- **Core role:** DMZs keep sensitive internal systems separate from public-facing ones and limit access to critical data.

- **Cloud & isolation:** VMs, containers, and cloud SaaS apps mean fewer on-site public servers, while isolation keeps workloads separate.

- **Hybrid cloud (like Azure):** A DMZ can sit between on-premises networks, VPNs, and cloud virtual networks to control and audit traffic.

- **IoT and OT security:** Smart factory and industrial systems (OT) often lack strong built-in cyber defenses, so DMZ segmentation helps protect critical machinery and data using layered models like the Purdue Model.

---