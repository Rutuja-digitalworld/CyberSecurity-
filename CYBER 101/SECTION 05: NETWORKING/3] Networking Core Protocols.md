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

# **Task 3: WHOIS 🔍**

## **1. What Is WHOIS?**

**WHOIS** is a service used to find information about the person or organization that registered a domain name.

- The domain registrant has the authority to manage its DNS records, such as A, AAAA and MX.
- Domain names can be registered for one or more years.
- An annual registration fee must be paid.
- Accurate contact information must be provided during registration.
- WHOIS is pronounced **"Who Is"** and is not an acronym.

<img width="702" height="527" alt="image" src="https://github.com/user-attachments/assets/657d427a-7cc8-4721-8656-45b19c12ca04" />

## **2. Information Available in WHOIS Records**

WHOIS records generally contain publicly available information about the domain registrant, such as:

- Registrant's name and organization.
- Phone number and email address.
- Address.
- Domain creation date.
- Last updated date.
- Registration expiration date.
- Registrar details.

**Privacy Protection:** If you don't want your contact information publicly visible, you can use a domain privacy service. It hides your personal information from WHOIS records.

## **3. How to Check WHOIS Records?**

WHOIS information can be checked using:

- Online WHOIS lookup services.
- Linux command-line tool `whois`.

**Command:**

```bash
whois example.com
```

<img width="875" height="685" alt="image" src="https://github.com/user-attachments/assets/d5d39dd0-35ae-4376-8fbe-d372d230f56f" />

<img width="962" height="245" alt="image" src="https://github.com/user-attachments/assets/d127f70a-54a7-4bd4-93c3-50403ca57325" />

Important fields:

| Field                   | Meaning                                          |
| ----------------------- | ------------------------------------------------ |
| Domain Name             | Registered domain name.                          |
| Registry Domain ID      | Unique domain identifier.                        |
| Registrar WHOIS Server  | WHOIS server of the registrar.                   |
| Registrar URL           | Registrar's website.                             |
| Updated Date            | Last date the record was updated.                |
| Creation Date           | Date the domain was registered.                  |
| Expiration Date         | Date the domain registration expires.            |
| Registrar               | Company through which the domain was registered. |
| Registrant Name         | Name of the domain owner/registrant.             |
| Registrant Organization | Organization associated with registration.       |
| Abuse Contact           | Email and phone number for reporting abuse.      |

**Example:** In the given output, `Registration Private` and `Domains By Proxy, LLC` indicate that domain privacy protection is being used.

**Remember:** WHOIS helps identify domain registration details, including the registrant, registrar, contact information and registration dates.

<img width="921" height="741" alt="image" src="https://github.com/user-attachments/assets/2fad35d0-13e8-4ef1-8c5e-83f084ab1150" />

<img width="953" height="190" alt="image" src="https://github.com/user-attachments/assets/64cc62f7-e487-4d5b-a205-4ff6be97c4c7" />

-----------------------

# **Task 4: HTTP(S) – Accessing the Web 🌐**

## **1. What Is HTTP and HTTPS?**

- **HTTP (Hypertext Transfer Protocol):** Used for communication between web browsers and web servers.
- **HTTPS (Hypertext Transfer Protocol Secure):** Secure version of HTTP.
- Both rely on **TCP** for communication.

### **Default Ports**

| Protocol            | TCP Port |
| ------------------- | -------- |
| HTTP                | 80       |
| HTTPS               | 443      |
| HTTP (alternative)  | 8080     |
| HTTPS (alternative) | 8443     |

## **2. Common HTTP Methods**
<img width="643" height="692" alt="image" src="https://github.com/user-attachments/assets/f930120e-b44e-4c83-bd76-6ffbd513faa1" />

HTTP methods define what action the browser requests from the web server.

| Method     | Purpose                                                                | Example                                |
| ---------- | ---------------------------------------------------------------------- | -------------------------------------- |
| **GET**    | Retrieves data from the server.                                        | Fetching an HTML page or image.        |
| **POST**   | Submits new data to the server.                                        | Submitting a form or uploading a file. |
| **PUT**    | Creates a new resource or updates and overwrites existing information. | Creating or replacing a file.          |
| **DELETE** | Deletes a specified resource from the server.                          | Deleting a file.                       |

## **3. HTTP Communication Using Wireshark**

In the given example, Firefox accesses the web server at `10.48.167.221`.

Using **Wireshark**, we can inspect the communication between the browser (client) and web server.

- **Red text:** Requests sent by the browser.
- **Blue text:** Responses sent by the web server.
- Additional information exchanged includes:
  - Web server version.
  - When the page was last modified.

This information is exchanged behind the scenes and is not necessarily displayed on the webpage.

<img width="862" height="680" alt="image" src="https://github.com/user-attachments/assets/ea4c7886-1c68-44e9-bf59-721ab9ad1058" />

## **4. Accessing a Web Server Using Telnet**

Telnet can be used to connect directly to an HTTP server through TCP port 80.

**Example HTTP request:**

```http
GET / HTTP/1.1
Host: anything
```

- `GET / HTTP/1.1` – Requests the default homepage.
- `Host: anything` – Specifies the hostname requested by the client.

Some servers may return the page without the `Host` header.

### **Accessing a Specific File**

To request `file.html`, use:

```http
GET /file.html HTTP/1.1
Host: anything
```

This method allows us to communicate directly with the web server using HTTP and is useful for **troubleshooting**.

## PRACTICAL HANDSON

<img width="920" height="250" alt="Screenshot 2026-12-30 122240" src="https://github.com/user-attachments/assets/a5b9de4e-0cc0-4881-87e6-8777ce19ec05" />

Follow these steps in the **AttackBox terminal** to find the hidden flag.

## **Step 1: Connect to the target using Telnet**

Run:

<img width="600" height="147" alt="Screenshot 2026-12-30 122519" src="https://github.com/user-attachments/assets/25835467-f4cf-442c-ad7c-a7355b3979ea" />


- `10.48.167.221` = target web server IP.
- `80` = HTTP port.

## **Step 2: Request the flag.html file**

After the connection is established, type:

```http
GET /flag.html HTTP/1.1
Host: 10.48.167.221
```
<img width="940" height="820" alt="Screenshot 2026-12-30 122559" src="https://github.com/user-attachments/assets/236f71f4-8a2f-40d8-8a13-6fcdb9d29b5f" />

**Important:** Press `Enter` twice after typing the `Host` line. The blank line tells the server that your HTTP request headers are complete.

## **Step 3: Read the response**

The server should return an HTTP response containing the contents of `flag.html`.

Look through the response body for the hidden flag. It will be in the format:

```plaintext
THM{...}
```
<img width="933" height="752" alt="Screenshot 2026-12-30 122622" src="https://github.com/user-attachments/assets/b26cbcd2-9695-4122-bd7f-0b67d06f4200" />

## **Step 4: Submit the flag**

Copy the exact flag from the response and paste it into the TryHackMe answer box.

<img width="962" height="248" alt="Screenshot 2026-12-30 122700" src="https://github.com/user-attachments/assets/89aae480-f2a7-4c21-a679-dba5f3d680f7" />

**Why this works:** Telnet establishes a TCP connection to the web server, and the `GET` request asks the server to return the specific file `/flag.html`.

