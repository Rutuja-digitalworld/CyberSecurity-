# **🔐 Task 1 – Introduction**

## **🛡️ Three Main Security Requirements**

Traditional protocols like HTTP, SMTP, POP3 and IMAP do not properly protect communication.

1. **🔒 Confidentiality:** Prevents unauthorised people from reading transmitted data.
2. **🛡️ Integrity:** Ensures data is not modified during transmission.
3. **✅ Authenticity:** Ensures communication is with the genuine server, not an attacker.

### **🔐 TLS (Transport Layer Security)**

- TLS protects communication by providing confidentiality, integrity and authenticity.
- It is added to existing protocols to make communication secure.
- The letter **S** in secure protocols stands for Secure.

| 🔓 Plaintext Protocol | 🔐 Secure Protocol |
| --------------------- | ------------------ |
| HTTP                  | HTTPS              |
| POP3                  | POP3S              |
| SMTP                  | SMTPS              |
| IMAP                  | IMAPS              |

## **💻 SSH (Secure Shell)**

- TELNET is insecure because it does not encrypt communication.
- SSH was created as a secure alternative to TELNET.
- It provides secure remote access to systems.
- SSH is extensible and offers additional security features for other protocols.

## **📚 Room Prerequisites**

Complete these three rooms before starting Networking Secure Protocols:

1. 🌐 Networking Concepts
2. 🔌 Networking Essentials
3. 📡 Networking Core Protocols
4. 🔐 Networking Secure Protocols (Current Room)

### **🎯 Learning Objectives**

- 🔐 SSL/TLS
- 🌐 Securing existing plaintext protocols:
  - HTTP
  - SMTP
  - POP3
  - IMAP
- 💻 How SSH replaced plaintext TELNET.
- 🛡️ How VPN (Virtual Private Network) creates a secure network over an insecure network.

# **🔐 Task 2 – TLS (Transport Layer Security)**

## **🕵️ Why Do We Need TLS?**

- Earlier, attackers could use packet-capturing tools to read chats, emails and passwords travelling across a network.
- Attackers used **Promiscuous Mode** to capture all network packets, even those not intended for their device.
- They could analyse captured packets and steal login credentials sent in **cleartext (unencrypted format)**.
- Nowadays, most services use encryption to protect login credentials.

## **📜 History of SSL and TLS**

- In the early 1990s, **Netscape Communications** recognised the need for secure communication on the World Wide Web.
- They developed SSL (Secure Sockets Layer).

| Year | Development                                              |
| ---- | -------------------------------------------------------- |
| 1995 | SSL 2.0 released as the first public version.            |
| 1999 | IETF developed TLS 1.0 as an upgrade to SSL 3.0.         |
| 2018 | TLS 1.3 released with significant protocol improvements. |

- **IETF:** Internet Engineering Task Force.
- TLS has evolved over more than two decades with improved security measures.
- TLS 1.3 is the current version discussed in this room.

## **🛡️ What is TLS?**

- TLS (Transport Layer Security) is a **cryptographic protocol** that operates at the OSI model's Transport Layer.
- It provides secure communication between a client and a server over an insecure network.
- It protects:
  - 🔒 **Confidentiality:** Prevents others from reading exchanged data.
  - 🛡️ **Integrity:** Prevents unauthorised modification of exchanged data.
- TLS makes online shopping, banking, messaging and email more secure.

## **🌐 Protocols Secured Using TLS**

TLS can be added to existing protocols to secure their communication.

| 🔓 Original Protocol | 🔐 Secure Protocol |
| -------------------- | ------------------ |
| HTTP                 | HTTPS              |
| DNS                  | DoT (DNS over TLS) |
| MQTT                 | MQTTS              |
| SIP                  | SIPS               |

- The appended **S** generally stands for Secure.
- This room covers HTTPS, SMTPS, POP3S and IMAPS.

## **⚙️ Technical Background – TLS Certificate**

### **📜 What is a TLS Certificate?**

A TLS certificate is a digital certificate used to identify a server or client and establish trust in its identity.

### **🔄 How is a TLS Certificate Issued?**

1. **CSR (Certificate Signing Request):** The server administrator creates a CSR.
2. **CA (Certificate Authority):** The CSR is submitted to a trusted CA.
3. **Verification:** The CA verifies the CSR.
4. **Certificate Issuance:** The CA issues a digitally signed certificate.
5. **Authentication:** Other hosts can verify the certificate's signature to confirm its validity.

### **🏢 Certificate Authority (CA)**

<img width="992" height="680" alt="image" src="https://github.com/user-attachments/assets/3ffb3022-86fa-4b80-aa03-6b9b8e07e26e" />

- CA stands for **Certificate Authority**.
- It is a trusted organisation that verifies certificate requests and issues digital certificates.
- The certificates of trusted authorities must be installed on a host to verify signed certificates.
- Web browsers generally come with trusted CA certificates installed by default.

### **💰 Let's Encrypt**

- Normally, getting a certificate signed may require an annual fee.
- **Let's Encrypt** provides free signed TLS certificates.

Website: [https://letsencrypt.org/](https://letsencrypt.org/?utm_source=chatgpt.com)

### **⚠️ Self-Signed Certificate**

- A self-signed certificate is created and signed by the server itself.
- No third-party Certificate Authority verifies it.
- Therefore, it cannot independently prove the server's authenticity.
- Browsers may display security warnings for self-signed certificates.

<img width="1617" height="323" alt="image" src="https://github.com/user-attachments/assets/9ddb20e3-69e4-4b01-ae63-e281e98e3b36" />

---------------------------

# **🌐 Task 3 – HTTPS (Hypertext Transfer Protocol Secure)**

## **🔓 HTTP (Hypertext Transfer Protocol)**

- HTTP relies on **TCP (Transmission Control Protocol)**.
- It uses **port 80** by default.
- HTTP traffic is transmitted in **cleartext (unencrypted format)**.
- Attackers can intercept and read the communication between a client and server using packet-capturing tools like Wireshark.

<img width="967" height="761" alt="image" src="https://github.com/user-attachments/assets/69e55d68-3c64-4891-94d4-e4bd24b017e2" />

### **🔄 Steps to Access a Webpage Using HTTP**

After resolving the domain name into an IP address, the client performs these steps:

1. 🤝 **TCP Three-Way Handshake:** Establishes a TCP connection with the target server.
2. 🌐 **HTTP Communication:** The client sends HTTP requests, such as `GET / HTTP/1.1`, and receives responses.

**Wireshark packet sequence:**

- **1:** TCP connection establishment (3 packets).
- **2:** HTTP request and response.
- **3:** TCP connection termination (3 packets).

<img width="983" height="637" alt="image" src="https://github.com/user-attachments/assets/b64b5160-ff9a-42ea-971a-92217507a867" />

## **🔐 HTTP Over TLS (HTTPS)**

- HTTPS stands for **Hypertext Transfer Protocol Secure**.
- HTTPS is basically **HTTP over TLS**.
- It encrypts HTTP communication to protect data from attackers.
- HTTPS uses **port 443** by default.

### **🔄 Steps to Access a Webpage Using HTTPS**

After resolving the domain name into an IP address, the client performs these three steps:

1. 🤝 **TCP Three-Way Handshake:** Establishes a TCP connection with the target server.
2. 🔐 **TLS Session Establishment:** Client and server negotiate and establish a secure TLS session.
3. 🌐 **HTTP Communication:** HTTP requests and responses are exchanged securely through TLS.

### **📊 Wireshark Packet Sequence**

| Marking | Communication                     |
| ------- | --------------------------------- |
| 1️⃣     | TCP Three-Way Handshake           |
| 2️⃣     | TLS Negotiation and Establishment |
| 3️⃣     | Encrypted Application Data        |

- Wireshark displays **Application Data** because the actual application protocol cannot be identified from the encrypted contents alone.
- The exchanged data is encrypted and cannot be read directly.

<img width="993" height="752" alt="image" src="https://github.com/user-attachments/assets/2a70f12e-0b14-4c7a-9d3a-68f52d52f47e" />

------------------------------

<img width="1226" height="140" alt="image" src="https://github.com/user-attachments/assets/38695941-32fa-429d-a703-3c62c51db4bd" />

<img width="980" height="691" alt="image" src="https://github.com/user-attachments/assets/be687935-8a67-4964-9886-e6818d85e0f3" />

## **🔑 Getting the Encryption Key**

<img width="992" height="747" alt="image" src="https://github.com/user-attachments/assets/6d984c83-c871-429e-9cc3-bd03ec17b597" />

- When TLS is added to HTTP, the exchanged HTTP packets become encrypted.
- Without the required decryption secrets, Wireshark cannot display the original HTTP contents.
- If the required decryption keys are provided to Wireshark, it can decrypt and display the HTTP traffic.
- The TCP and TLS handshakes remain unchanged.
- After decryption, HTTP requests like `GET` and their responses become visible again.

<img width="966" height="762" alt="image" src="https://github.com/user-attachments/assets/32badbc4-1628-485a-8f13-56858f42f572" />

### **📌 Key Takeaway**

- TLS provides security to HTTP without requiring changes to lower or higher network layers.
- **TCP and IP remain unchanged.**
- HTTP is transmitted over TLS instead of being sent directly over TCP.

## **⚖️ HTTP vs HTTPS**

| Feature         | HTTP                        | HTTPS                              |
| --------------- | --------------------------- | ---------------------------------- |
| Full Form       | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Default Port    | 80                          | 443                                |
| Security        | Unencrypted                 | Encrypted using TLS                |
| Data Visibility | Readable in packet captures | Encrypted in packet captures       |
| Protocol        | HTTP over TCP               | HTTP over TLS over TCP             |
