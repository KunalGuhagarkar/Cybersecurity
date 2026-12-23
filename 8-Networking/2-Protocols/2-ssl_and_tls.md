# SSL (Secure Sockets Layer) and TLS (Transport Layer Security)

**Resources:** [What is SSL? | SSL definition](https://www.cloudflare.com/en-gb/learning/ssl/what-is-ssl/)  [TLS Basics](https://www.internetsociety.org/deploy360/tls/basics/) 

**YouTube:** [TLS vs SSL - What's the Difference?](https://www.youtube.com/watch?v=J7fI_jH7L84)


## What is SSL?

SSL (Secure Sockets Layer) is an encryption-based Internet security protocol for establishing authenticated and encrypted links between networked computers.

SSL is the predecessor to the modern [TLS](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/) encryption used today.


## How does SSL/TLS Work?

- In order to provide a high degree of [privacy](https://www.cloudflare.com/learning/privacy/what-is-data-privacy/), SSL encrypts data that is transmitted across the web. This means that anyone who tries to intercept this data will only see a garbled mix of characters that is nearly impossible to decrypt.
  
- SSL initiates an **authentication** process called a [handshake](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/) between two communicating devices to ensure that both devices are really who they claim to be.
  
- SSL also digitally signs data in order to provide **data integrity**, verifying that the data is not tampered with before reaching its intended recipient.


## Why is SSL/TLS important?

Originally, data on the Web was transmitted in plaintext that anyone could read if they intercepted the message. For example, if a consumer visited a shopping website, placed an order, and entered their credit card number on the website, that credit card number would travel across the Internet unconcealed.

SSL was created to correct this problem and protect user privacy. By encrypting any data that goes between a user and a web server, SSL ensures that anyone who intercepts the data can only see a scrambled mess of characters. The consumer's credit card number is now safe, only visible to the shopping website where they entered it.

SSL also stops certain kinds of cyber attacks: It authenticates web servers, which is important because attackers will often try to set up fake websites to trick users and steal data. It also prevents attackers from tampering with data in transit, like a tamper-proof seal on a medicine container.


## What is an SSL Certificate?

SSL can only be implemented by websites that have an [SSL certificate](https://www.cloudflare.com/learning/ssl/what-is-an-ssl-certificate/) (technically a "TLS certificate"). An SSL certificate is like an ID card or a badge that proves someone is who they say they are. SSL certificates are stored and displayed on the Web by a website's or application's server.

One of the most important pieces of information in an SSL certificate is the website's public [key](https://www.cloudflare.com/learning/ssl/what-is-a-cryptographic-key/). The [public key](https://www.cloudflare.com/learning/ssl/how-does-public-key-encryption-work/) makes encryption and authentication possible. A user's device views the public key and uses it to establish secure encryption keys with the web server. Meanwhile the web server also has a private key that is kept secret; the private key decrypts data encrypted with the public key.

Certificate authorities (CA) are responsible for issuing SSL certificates.


### Types of SSL Certificates

#### Certificate Coverage (Which Domains It Protects)

- **Single-domain:** Covers 1 exact domain (e.g., `example.com`).

- **Wildcard:** Covers 1 domain **plus all its subdomains** (e.g., `*.example.com` → `blog.example.com`, `api.example.com`).

- **Multi-domain:** Covers multiple different/unrelated domains on one cert.


#### Validation Levels (How Hard the CA Checks Who You Are)

- **DV (Domain Validation):** Fastest/cheapest—just proves you control the domain.

- **OV (Organization Validation):** CA also verifies the business exists and contacts them.

- **EV (Extended Validation):** Strictest background check into the organization's legal/operational identity.


