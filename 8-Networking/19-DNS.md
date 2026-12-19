# Domain Name System (DNS)

**Resources:** [What is DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)

**YouTube:** 

[DNS Explained in 100 Seconds](https://www.youtube.com/watch?v=UVR9lhUGAyU) 

[What is DNS (Domain Name System)?](https://www.youtube.com/watch?v=nyH0nYhMW9M 

[How a DNS Server (Domain Name System) works.](https://www.youtube.com/watch?v=mpQZVYPuDGU)

## What is DNS?

The Domain Name System (DNS) is the phonebook of the Internet. Humans access information online through [domain names](https://www.cloudflare.com/learning/dns/glossary/what-is-a-domain-name/), like nytimes.com or espn.com. Web browsers interact through [Internet Protocol (IP)](https://www.cloudflare.com/learning/network-layer/internet-protocol/) addresses. DNS translates domain names to [IP addresses](https://www.cloudflare.com/learning/dns/glossary/what-is-my-ip-address/) so browsers can load Internet resources.

Each device connected to the Internet has a unique IP address which other machines use to find the device. DNS servers eliminate the need for humans to memorize IP addresses such as 192.168.1.1 (in IPv4), or more complex newer alphanumeric IP addresses such as 2400:cb00:2048:1::c629:d7a2 (in IPv6).


## How DNS Works?

The process of DNS resolution involves converting a hostname (such as www.example.com) into a computer-friendly IP address (such as 192.168.1.1). An IP address is given to each device on the Internet, and that address is necessary to find the appropriate Internet device - like a street address is used to find a particular home. When a user wants to load a webpage, a translation must occur between what a user types into their web browser (example.com) and the machine-friendly address necessary to locate the example.com webpage.

In order to understand the process behind the DNS resolution, it’s important to learn about the different hardware components a DNS query must pass between. For the web browser, the DNS lookup occurs "behind the scenes" and requires no interaction from the user’s computer apart from the initial request.

### There are 4 DNS servers involved in loading a webpage:

- **[DNS recursor resolver](https://www.cloudflare.com/learning/dns/dns-server-types/)** - The recursor can be thought of as a librarian who is asked to go find a particular book somewhere in a library. The DNS recursor is a server designed to receive queries from client machines through applications such as web browsers. Typically the recursor is then responsible for making additional requests in order to satisfy the client’s DNS query.

- **Root nameserver** - The [root server](https://www.cloudflare.com/learning/dns/glossary/dns-root-server/) is the first step in translating (resolving) human readable host names into IP addresses. It can be thought of like an index in a library that points to different racks of books - typically it serves as a reference to other more specific locations.
  
- **[TLD nameserver](https://www.cloudflare.com/learning/dns/dns-server-types/)** - The top level domain server ([TLD](https://www.cloudflare.com/learning/dns/top-level-domain/)) can be thought of as a specific rack of books in a library. This nameserver is the next step in the search for a specific IP address, and it hosts the last portion of a hostname (In example.com, the TLD server is “com”).
  
- **[Authoritative nameserver](https://www.cloudflare.com/learning/dns/dns-server-types/)** - This final nameserver can be thought of as a dictionary on a rack of books, in which a specific name can be translated into its definition. The authoritative nameserver is the last stop in the nameserver query. If the authoritative name server has access to the requested record, it will return the IP address for the requested hostname back to the DNS Recursor (the librarian) that made the initial request.


## Steps in a DNS Lookup
![](../assets/Pasted%20image%2020261219192732.png)

#### The 8 steps in a DNS lookup:

1. A user types ‘example.com’ into a web browser and the query travels into the Internet and is received by a DNS recursive resolver.
   
2. The resolver then queries a DNS root nameserver (.).
   
3. The root server then responds to the resolver with the address of a Top Level Domain (TLD) DNS server (such as .com or .net), which stores the information for its domains. When searching for example.com, our request is pointed toward the .com TLD.
   
4. The resolver then makes a request to the .com TLD.
   
5. The TLD server then responds with the IP address of the domain’s nameserver, example.com.
   
6. Lastly, the recursive resolver sends a query to the domain’s nameserver.
   
7. The IP address for example.com is then returned to the resolver from the nameserver.
   
8. The DNS resolver then responds to the web browser with the IP address of the domain requested initially.

Once the 8 steps of the DNS lookup have returned the IP address for example.com, the browser is able to make the request for the web page:

9. The browser makes a [HTTP](https://www.cloudflare.com/learning/ddos/glossary/hypertext-transfer-protocol-http/) request to the IP address.
   
10. The server at that IP returns the webpage to be rendered in the browser (step 10).


## What is a DNS Resolver?

The DNS resolver is the first stop in the DNS lookup, and it is responsible for dealing with the client that made the initial request. The resolver starts the sequence of queries that ultimately leads to a URL being translated into the necessary IP address.

Note: A typical uncached DNS lookup will involve both recursive and iterative queries.

It's important to differentiate between a [recursive DNS](https://www.cloudflare.com/learning/dns/what-is-recursive-dns/) query and a recursive DNS resolver. The query refers to the request made to a DNS resolver requiring the resolution of the query. A DNS recursive resolver is the computer that accepts a recursive query and processes the response by making the necessary requests.


## Types of Recursive Queries

In a typical DNS lookup three types of queries occur. By using a combination of these queries, an optimized process for DNS resolution can result in a reduction of distance traveled. In an ideal situation cached record data will be available, allowing a DNS name server to return a non-recursive query.

#### 3 types of DNS queries:

1. **Recursive query** - In a recursive query, a DNS client requires that a DNS server (typically a DNS recursive resolver) will respond to the client with either the requested resource record or an error message if the resolver can't find the record.
   
2. **Iterative query** - in this situation the DNS client will allow a DNS server to return the best answer it can. If the queried DNS server does not have a match for the query name, it will return a referral to a DNS server authoritative for a lower level of the domain namespace. The DNS client will then make a query to the referral address. This process continues with additional DNS servers down the query chain until either an error or timeout occurs.
   
3. **Non-recursive query** - typically this will occur when a DNS resolver client queries a DNS server for a record that it has access to either because it's authoritative for the record or the record exists inside of its cache. Typically, a DNS server will cache DNS records to prevent additional bandwidth consumption and load on upstream servers.


## What is DNS caching? Where does DNS caching occur?

**DNS caching** saves recent domain-to-IP lookups nearby so your device doesn't have to walk the full DNS hierarchy every time. Each copy expires after its **TTL (Time-to-Live)**—the countdown timer set by the domain owner so stale records eventually refresh.

### The Cache Lookup Order (Closest to Farthest)

1. **Browser cache (first stop):** Fastest check inside the app itself (in Chrome, you can inspect it at `chrome://net-internals/#dns`).

2. **OS stub resolver cache (last local stop):** Your operating system's DNS client checks its own cache before letting traffic leave the machine.

3. **ISP / Recursive resolver cache (network stop):** If still missing, your device sends a recursive query out to the resolver. It checks its cache for the final IP (**A/AAAA** record) first.

### Partial-Cache Shortcuts at the Resolver

Even when the resolver doesn't have the final IP address, cached "middle" records let it skip upstream hops:

|**What the resolver has cached**|**What it does next**|**What it skips**|
|---|---|---|
|**NS records** (authoritative name servers)|Queries the domain's authoritative servers directly|Root and TLD (e.g., `.com`) servers|
|**TLD info** (e.g., `.com` servers)|Queries the TLD servers directly|Root servers|
|**Nothing (e.g., after a flush)**|Starts from the root servers|Nothing—full walk|
