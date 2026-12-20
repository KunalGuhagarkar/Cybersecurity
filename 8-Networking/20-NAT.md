# NAT (Network Address Translation)

**Resources:** [What Is Network Address Translation (NAT)?](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-network-address-translation-nat.html)]

**YouTube:** [NAT explained](https://www.youtube.com/watch?v=FTUV0t6JaDA)


## What is Network Address Translation (NAT)?

Network Address Translation (NAT) is a service that enables private IP networks to use the internet and cloud. NAT translates private IP addresses in an internal network to a public IP address before packets are sent to an external network.

![](../assets/Pasted%20image%2020261220105314.png)


## How does NAT work?

Network Address Translation (NAT) is a service that operates on a router or edge platform to connect private networks to public networks like the internet. NAT is often implemented at the WAN edge router to enable internet access in core, campus, branch, and colocation sites.

With NAT, an organization needs one IP address or one limited public IP address to represent an entire group of devices as they connect outside their network. Port Address Translation (PAT) enables one single IP to be shared by multiple hosts using IP and port address translation.


## Is NAT a security feature on a router?

NAT is a networking feature that can help reduce organisational security risk by hiding internal networks from public networks. By default, outside public IPs cannot communicate to an internal private IP host if there is no pre-existing NAT translation. So, NAT separates public and private networks.

Additionally, organisations that use NAT can implement and maintain multilayer security to block threats and protect against malicious activity. Your edge platform may be able to perform these essential security services.


## How can NAT help transition to IPv6?

While IPv6 offers a large number of IP address space to fulfill increasing host demands in today's networks, chances are you need IPv6 and IPv4 addresses to coexist in your network.

NAT can help support this coexistence and transition, allowing IPv6-only devices to communicate with IPv4-only devices and vice versa. NAT allows organizations to connect IPv6 and IPv4 networks using NAT64 translations.

As a networking service, it's important that NAT is supported with underlay performance.


## NAT Features and Benefits

- **Multicloud & Remote Connectivity:** Translates IPs for on-premises, remote, and multi-cloud workloads accessing or publishing cloud services.

- **Carrier-Grade NAT (CGNAT) & NAT444:** Scales translations (often tens of millions) for ISPs and large networks; **NAT444** routes traffic through three IPv4 domains (customer private → carrier private → public internet) to stretch IPv4 supply.

- **High Availability (HA):**
    
    - **Stateless NAT HA:** Standby doesn't mirror translation tables; failover is fast, but active flows must re-create translations on the new active router.
    
    - **Stateful NAT HA:** Standby syncs translation state so live sessions survive failover without re-creating mappings.
    

- **NAT64 & Interchassis Redundancy:** Translates between IPv6 and IPv4 (**stateless** = no session bindings; **stateful** = tracks bindings/mappings). **Interchassis redundancy** pairs devices in redundancy groups as hot standbys for application-level continuity.

- **Application-Level Gateways (ALGs):** Layer 7 helpers that inspect and rewrite IP/port info embedded _inside_ packet payloads (e.g., signaling/media protocols like SIP) and keep control/data channels tied together.

- **High-Speed Logging (HSL):** Streams binding and session create/destroy events (IPs, ports, protocol, timestamp, event type) to external collectors faster than traditional syslog can sustain at high translation volumes.

