# HTTP and HTTPS

**Resources:** [An Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview) [What is HTTPS?](https://www.cloudflare.com/en-gb/learning/ssl/what-is-https/)


## HTTP (HyperText Transfer Protocol)

**HTTP** is a [protocol](https://developer.mozilla.org/en-US/docs/Glossary/Protocol) for fetching resources such as HTML documents. It is the foundation of any data exchange on the Web and it is a client-server protocol, which means requests are initiated by the recipient, usually the Web browser. A complete document is typically constructed from resources such as text content, layout instructions, images, videos, scripts, and more.

![](../../assets/Pasted%20image%2020261221192254.png)

Clients and servers communicate by exchanging individual messages (as opposed to a stream of data). The messages sent by the client are called _requests_ and the messages sent by the server as an answer are called _responses_.

![](../../assets/Pasted%20image%2020261221192318.png)


## Components of HTTP-based Systems

HTTP is a client-server protocol: requests are sent by one entity, the user-agent (or a proxy on behalf of it). Most of the time the user-agent is a Web browser, but it can be anything, for example, a robot that crawls the Web to populate and maintain a search engine index.

Each individual request is sent to a server, which handles it and provides an answer called the _response_. Between the client and the server there are numerous entities, collectively called [proxies](https://developer.mozilla.org/en-US/docs/Glossary/Proxy_server), which perform different operations and act as gateways or [caches](https://developer.mozilla.org/en-US/docs/Glossary/Cache), for example.

![An HTTP request from a client forwarded by several proxies to a server and a response taking the same route back to the client.|720](https://mdn.github.io/shared-assets/images/diagrams/http/overview/client-server-chain.svg)

In reality, there are more computers between a browser and the server handling the request: there are routers, modems, and more. Thanks to the layered design of the Web, these are hidden in the network and transport layers. HTTP is on top, at the application layer. Although important for diagnosing network problems, the underlying layers are mostly irrelevant to the description of HTTP.

### The Three Sides of an HTTP Exchange

- **Client (User-Agent):** Almost always a browser, though `curl`, scripts, or dev tools count too. It always starts the request/response cycle, fetches HTML first, parses it, fires follow-up requests for CSS/JS/media, runs scripts that can update the DOM later, and turns links into new HTTP requests.

- **Server:** Logically one endpoint, physically often a cluster behind load balancers, caches, databases, or app tiers. Multiple virtual sites can also share one machine and one IP thanks to HTTP/1.1's `Host` header.

- **Proxies:** Intermediaries operating at the application layer (unlike lower-layer routers/switches that just forward packets). They can be **transparent** (pass requests through unaltered) or **non-transparent** (modify headers/payloads), handling caching, filtering, load balancing, auth, and logging.

### What HTTP Controls

- **Caching:** Headers dictate whether browsers or intermediate proxies can store responses, for how long, or whether a client demands a fresh copy (bypassing stale cached entries).

- **Relaxing the origin constraint:** Browsers normally lock down data by **same-origin** rules to block cross-site snooping; HTTP headers (such as CORS policies) let servers selectively allow controlled cross-domain sharing.

- **Authentication:** Gates restricted resources using HTTP auth challenges (e.g., `WWW-Authenticate`) or cookie-backed login/session flows.

- **Proxy and tunneling:** Lets traffic traverse internal network boundaries and mask origin/client IPs via proxies—and using `CONNECT` or lower-level helpers like SOCKS, carry non-HTTP traffic too.

- **Sessions:** Layers stateful continuity on top of a stateless protocol via cookies, tying separate requests to carts, preferences, or account state.


## HTTP Flow

An **HTTP flow** is the end-to-end sequence a client follows to talk to a server (or proxy): establish a TCP connection, send a request, read the response, and decide whether to keep or close that connection.

### The 4 Steps of an HTTP Flow

1. **Open (or reuse) a TCP connection:** Handshake with the target or proxy. Clients can open a fresh socket, reuse a persistent one, or run parallel connections.

2. **Send an HTTP request:** Before HTTP/2, requests are plain text (method, path, version, headers, optional body). In HTTP/2+, the same semantics are split into binary frames.

3. **Read the HTTP response:** Status line (`200 OK`), response headers (caching validators like `ETag`/`Last-Modified`, `Content-Type`, `Content-Length`), blank line, then the payload.

4. **Close or reuse the connection:** Keep-alive lets later requests share the socket; closing frees resources.


### Requests

An example HTTP request:

![Overview of an HTTP GET request with headers|559](https://mdn.github.io/shared-assets/images/diagrams/http/overview/http-request.svg)

- An HTTP [method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods), usually a verb like [`GET`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/GET), [`POST`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST), or a noun like [`OPTIONS`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/OPTIONS) or [`HEAD`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/HEAD) that defines the operation the client wants to perform. Typically, a client wants to fetch a resource (using `GET`) or post the value of an [HTML form](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms) (using `POST`), though more operations may be needed in other cases.
- The path of the resource to fetch; the URL of the resource stripped from elements that are obvious from the context, for example without the [protocol](https://developer.mozilla.org/en-US/docs/Glossary/Protocol) (`http://`), the [domain](https://developer.mozilla.org/en-US/docs/Glossary/Domain) (here, `developer.mozilla.org`), or the TCP [port](https://developer.mozilla.org/en-US/docs/Glossary/Port) (here, `80`).
- The version of the HTTP protocol.
- Optional [headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers) that convey additional information for the servers.
- A body, for some methods like `POST`, similar to those in responses, which contain the resource sent.

### Response

An example response:

![Overview of a '200 OK' HTTP response to a GET request including response headers.|598](https://mdn.github.io/shared-assets/images/diagrams/http/overview/http-response.svg)

Responses consist of the following elements:

- The version of the HTTP protocol they follow.
- A [status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status), indicating if the request was successful or not, and why.
- A status message, a non-authoritative short description of the status code.
- HTTP [headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers), like those for requests.
- Optionally, a body containing the fetched resource.


# HTTPS

Hypertext transfer protocol secure (HTTPS) is the secure version of [HTTP](https://www.cloudflare.com/learning/ddos/glossary/hypertext-transfer-protocol-http/), which is the primary protocol used to send data between a web browser and a website. HTTPS is encrypted in order to increase security of data transfer. This is particularly important when users transmit sensitive data, such as by logging into a bank account, email service, or health insurance provider.

Any website, especially those that require login credentials, should use HTTPS. In modern web browsers such as Chrome, websites that do not use HTTPS are marked differently than those that are. Look for a padlock in the URL bar to signify the webpage is secure. Web browsers take HTTPS seriously; [Google Chrome and other browsers flag all non-HTTPS websites as not secure.](https://www.cloudflare.com/learning/ssl/why-use-https/)

## How does HTTPS work?

HTTPS uses an [encryption](https://www.cloudflare.com/learning/ssl/what-is-encryption/) protocol to encrypt communications. The protocol is called [Transport Layer Security (TLS)](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/), although formerly it was known as [Secure Sockets Layer (SSL)](https://www.cloudflare.com/learning/ssl/what-is-ssl/). This protocol secures communications by using what’s known as an [asymmetric public key infrastructure](https://www.cloudflare.com/learning/ssl/how-does-public-key-encryption-work/). This type of security system uses two different keys to encrypt communications between two parties:

1. The private key - this key is controlled by the owner of a website and it’s kept, as the reader may have speculated, private. This key lives on a web server and is used to decrypt information encrypted by the public key.
2. The public key - this key is available to everyone who wants to interact with the server in a way that’s secure. Information that’s encrypted by the public key can only be decrypted by the private key.

## Why is HTTPS important? What happens if a website doesn’t have HTTPS?

HTTPS prevents websites from having their information broadcast in a way that’s easily viewed by anyone snooping on the network. When information is sent over regular HTTP, the information is broken into packets of data that can be easily “sniffed” using free software. This makes communication over the an unsecure medium, such as public Wi-Fi, highly vulnerable to interception. In fact, all communications that occur over HTTP occur in plain text, making them highly accessible to anyone with the correct tools, and vulnerable to [on-path attacks](https://www.cloudflare.com/learning/security/threats/on-path-attack/).

With HTTPS, traffic is encrypted such that even if the packets are sniffed or otherwise intercepted, they will come across as nonsensical characters. Let’s look at an example:

#### Before encryption:

```
This is a string of text that is completely readable
```

#### After encryption:

```
ITM0IRyiEhVpa6VnKyExMiEgNveroyWBPlgGyfkflYjDaaFf/Kn3bo3OfghBPDWo6AfSHlNtL8N7ITEwIXc1gU5X73xMsJormzzXlwOyrCs+9XCPk63Y+z0=
```

In websites without HTTPS, it is possible for Internet service providers (ISPs) or other intermediaries to inject content into webpages without the approval of the website owner. This commonly takes the form of advertising, where an ISP looking to increase revenue injects paid advertising into the webpages of their customers. Unsurprisingly, when this occurs, the profits for the advertisements and the quality control of those advertisements are in no way shared with the website owner. HTTPS eliminates the ability of unmoderated third parties to inject advertising into web content.


## What port does HTTPS use?

HTTPS uses port 443. This differentiates HTTPS from HTTP, which uses port 80.


## How else is HTTPS different from HTTP?

Technically speaking, HTTPS is not a separate protocol from HTTP. It is simply using TLS/SSL encryption over the HTTP protocol. HTTPS occurs based upon the transmission of [TLS/SSL certificates](https://www.cloudflare.com/learning/ssl/what-is-an-ssl-certificate/), which verify that a particular provider is who they say they are.

When a user connects to a webpage, the webpage will send over its SSL certificate which contains the public key necessary to start the secure session. The two computers, the client and the server, then go through a process called an SSL/TLS handshake, which is a series of back-and-forth communications used to establish a secure connection. To take a deeper dive into encryption and the SSL/TLS handshake, [read about what happens in a TLS handshake](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/).


## How does a website start using HTTPS?

Many website hosting providers and other services will offer TLS/SSL certificates for a fee. These certificates will be often be shared amongst many customers. More expensive certificates are available which can be individually registered to particular web properties.

All websites using Cloudflare [receive HTTPS for free](https://www.cloudflare.com/application-services/products/ssl/) using a shared certificate (the technical term for this is a multi-domain SSL certificate). Setting up a free account will guarantee a web property receives continually updated HTTPS protection. You can also explore our paid plans for individual certificates and other features. In either case, a web property receives all the benefits of using HTTPS.

![](../../assets/Pasted%20image%2020261221233158.png)
