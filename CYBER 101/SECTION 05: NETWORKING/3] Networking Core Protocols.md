# **Networking Core Protocols 🌐**

## **Task 1: Introduction**

### **1. Room Prerequisites**

Basic understanding of:

- ISO OSI Model and its layers.
- TCP/IP Model and its layers.
- Ethernet, IP, and TCP protocols.

**Recommended:** Complete Networking Concepts before starting this room.

### **2. Learning Objectives**

This room covers the following protocols:

| Protocol | Purpose                                       |
| -------- | --------------------------------------------- |
| WHOIS    | Retrieves domain registration information.    |
| DNS      | Resolves domain names into IP addresses.      |
| HTTP     | Transfers web pages and web content.          |
| FTP      | Transfers files between systems.              |
| SMTP     | Sends emails.                                 |
| POP3     | Downloads emails from a mail server.          |
| IMAP     | Accesses and manages emails on a mail server. |

-----------------------------

# **Task 2: DNS – Remembering Addresses 🌐**

## **1. What Is DNS?**

**DNS (Domain Name System)** converts domain names into IP addresses.

- Humans remember names like `google.com`.
- Computers communicate using IP addresses.
- DNS helps find the IP address associated with a domain name.

**Example:** When you type `example.com` in your browser, DNS finds its IP address.

## **2. DNS Protocol Details**

- **OSI Layer:** Application Layer (Layer 7).
- **UDP Port:** 53 (default).
- **TCP Port:** 53 (default fallback).

## **3. Types of DNS Records**

### **1. A Record (Address Record)**

- Maps a hostname/domain name to one or more **IPv4 addresses**.
- Example: `example.com` → `172.17.2.172`

### **2. AAAA Record (Quad-A Record)**

- Similar to the A record, but maps a hostname to an **IPv6 address**.
- It is called Quad-A because it has four A's.
- Remember: AAA refers to Authentication, Authorization and Accounting, not a DNS record.

### **3. CNAME Record (Canonical Name Record)**

- Maps one domain name to another domain name.
- Example: `www.example.com` → `example.com`
- It can also point to another domain, such as `example.org`.

### **4. MX Record (Mail Exchange Record)**

- Specifies the **mail server** responsible for handling emails for a domain.
- When sending an email to `test@example.com`, the mail server queries DNS for the MX record to find the correct mail server.
**Examples:**

- `example.com` → A record → `172.17.2.172`
- `www.example.com` → CNAME → `example.com`
- `test@example.com` → MX record helps identify the email server.

## **4. Looking Up IP Addresses Using nslookup**

The `nslookup` command is used to find the IP address of a domain.

**Command:**
<img width="1542" height="388" alt="image" src="https://github.com/user-attachments/assets/7ce0723e-6f85-4300-99a0-fcdc59f79c02" />

**Output:**
This shows that `www.example.com` resolves to the IPv4 address `93.184.215.14`.

The output also shows an IPv6 address:

```plaintext
2606:2800:21f:cb07:6820:80da:af6b:8b2c
```

## **5. DNS Packet Capture Analysis**

**Command:**
<img width="1527" height="257" alt="image" src="https://github.com/user-attachments/assets/35a500ad-a344-4fe2-8b14-7f90990888bc" />


- `tshark` – Network packet analyzer.
- `-r` – Reads a packet capture file.
- `dns-query.pcapng` – Capture file.
- `-Nn` – Controls name resolution; `-n` disables network address and port resolution.

### **Four Packets Observed**

| Packet | Action                                         |
| ------ | ---------------------------------------------- |
| 1      | Client sends DNS query for A record (IPv4).    |
| 2      | DNS server responds with IPv4 address.         |
| 3      | Client sends DNS query for AAAA record (IPv6). |
| 4      | DNS server responds with IPv6 address.         |

<img width="1612" height="310" alt="image" src="https://github.com/user-attachments/assets/249df70e-ee69-4a32-90fe-5e08453359c6" />

-------------------------

