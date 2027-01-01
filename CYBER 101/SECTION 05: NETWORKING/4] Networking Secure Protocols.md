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

------------------

<img width="1243" height="97" alt="image" src="https://github.com/user-attachments/assets/b58a7677-7d5a-4795-890e-5d889d2c5518" />

Answer: Packet 10

### **🔍 How to find it in Wireshark?**

1. Open `HTTPS-TryHackMe-Example.pcapng`.
2. Apply the filter:
   ```wireshark
   http.request
   ```
3. Look for the HTTP request containing **GET /login**.
4. Check the **No.** column to identify its packet number.
5. The packet number is **10**.

- Packet 10: Contains the `GET /login` request after TLS decryption.

**Remember:** HTTPS encrypts HTTP requests. You need the appropriate TLS decryption secrets to inspect the actual GET request in Wireshark.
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

--------------------------------

# **📧 Task 4 – SMTPS, POP3S, and IMAPS**

## **🔐 Secure Email Protocols**

- Adding **TLS (Transport Layer Security)** to SMTP, POP3 and IMAP is similar to adding TLS to HTTP.
- The letter **S** stands for **Secure**.
- These protocols use TLS to encrypt communication and protect data.
- Just like HTTPS, secure email protocols work over TLS.

### **📊 Insecure Protocols – Default TCP Ports**

| Protocol | Default TCP Port |
| -------- | ---------------- |
| 🌐 HTTP  | 80               |
| 📤 SMTP  | 25               |
| 📩 POP3  | 110              |
| 📬 IMAP  | 143              |

### **🔒 Secure Protocols – Default TCP Ports**

| Protocol | Default TCP Port |
| -------- | ---------------- |
| 🌐 HTTPS | 443              |
| 📤 SMTPS | 465, 587         |
| 📩 POP3S | 995              |
| 📬 IMAPS | 993              |

## **📝 Important Points**

- **SMTP → SMTPS:** Secure email sending.
- **POP3 → POP3S:** Secure email receiving/downloading.
- **IMAP → IMAPS:** Secure email access and synchronisation.
- **HTTP → HTTPS:** Secure web communication.

<img width="1223" height="147" alt="image" src="https://github.com/user-attachments/assets/80b2ff70-9a64-43f2-837d-b0feb85b9215" />

-----------------------------

# **💻 Task 5 – SSH (Secure Shell)**

## **🔐 What is SSH?**

- **SSH (Secure Shell)** is a secure protocol used to access and manage remote systems.
- TELNET sends data in **cleartext**, making it easy for attackers to steal login credentials.
- SSH solves this problem by encrypting communication.

## **📜 History of SSH**

| Year | Development                                                              |
| ---- | ------------------------------------------------------------------------ |
| 1995 | Tatu Ylönen developed SSH-1 and released it as freeware.                 |
| 1996 | SSH-2 was introduced as a more secure version.                           |
| 1999 | OpenBSD developers released OpenSSH (open-source implementation of SSH). |

\- Most SSH clients today are based on OpenSSH.

## **🛡️ Benefits of SSH**

- **🔑 Secure Authentication:** Supports password, public key and two-factor authentication.
- **🔒 Confidentiality:** Encrypts data and protects against eavesdropping.
- **🛡️ Integrity:** Prevents unauthorised modification of data.
- **🚇 Tunneling:** Creates a secure tunnel to route other protocols through SSH.
- **🖥️ X11 Forwarding:** Allows graphical applications on remote Unix-like systems to run over the network.

## **⚙️ SSH Commands**

**1. Connect using username:**

```bash
ssh username@hostname
```

**2. Connect using current username:**

```bash
ssh hostname
```

**3. Enable graphical applications (X11 Forwarding):**

```bash
ssh 192.168.124.148 -X
```

- `-X` allows graphical applications to run over SSH.
- A suitable graphical system must be installed on the local system.

<img width="1340" height="735" alt="image" src="https://github.com/user-attachments/assets/21c76fb8-6158-40a4-b379-cecb981a6c8c" />

## **🔌 Default Port Numbers**

| Protocol | Default Port |
| -------- | ------------ |
| TELNET   | 23           |
| SSH      | 22           |

**📌 Remember:** SSH is the secure replacement for TELNET. It provides encrypted remote access over a network.

<img width="1642" height="152" alt="image" src="https://github.com/user-attachments/assets/153e3a00-1549-42da-aad9-fd36906bcadb" />

----------------------

# **📂 Task 6 – SFTP and FTPS**

## **🔐 SFTP (SSH File Transfer Protocol)**

- SFTP stands for **SSH File Transfer Protocol**.
- It is used for secure file transfer.
- It is part of the SSH protocol suite.
- It uses **port 22**, same as SSH.
- It can be enabled through the OpenSSH server configuration.

### **⚙️ SFTP Commands**

**1. Connect to SFTP server:**

```bash
sftp username@hostname
```

**2. Download a file:**

```bash
get filename
```

**3. Upload a file:**

```bash
put filename
```

\- SFTP commands are generally Unix-like and may differ from FTP commands.

## **🔒 FTPS (File Transfer Protocol Secure)**

- FTPS stands for **File Transfer Protocol Secure**.
- It uses **TLS** to secure FTP communication.
- It requires certificate setup.
- It uses separate connections for control and data transfer.
- It can be difficult to configure with strict firewalls.

## **📊 SFTP vs FTPS**

| Feature           | SFTP                                 | FTPS                                  |
| ----------------- | ------------------------------------ | ------------------------------------- |
| Full Form         | SSH File Transfer Protocol           | File Transfer Protocol Secure         |
| Security          | SSH                                  | TLS                                   |
| Default Port      | 22                                   | 990 (usually)                         |
| Certificate Setup | Not required in the same way as FTPS | Required                              |
| Connection        | SSH connection                       | Separate control and data connections |

## HANDS ON PRACTICAL 

<img width="917" height="735" alt="Screenshot 2026-12-31 125849" src="https://github.com/user-attachments/assets/7aa0ddf8-8283-4124-8e9b-ec6161f93867" />

<img width="911" height="807" alt="Screenshot 2026-12-31 130231" src="https://github.com/user-attachments/assets/bafa0f07-b13e-46ea-b070-bf8da553af98" />

<img width="898" height="771" alt="Screenshot 2026-12-31 130552" src="https://github.com/user-attachments/assets/5d4bd267-bfd3-434a-95fe-ac47afb06020" />

<img width="788" height="312" alt="Screenshot 2026-12-31 130411" src="https://github.com/user-attachments/assets/180f4884-3a15-4deb-b7cf-b4b1e2b30e45" />

<img width="675" height="330" alt="image" src="https://github.com/user-attachments/assets/b31f3d38-0913-4c25-ad1c-6f4662eba88e" />

--------------------------------

# **🌐 Task 7 – VPN (Virtual Private Network)**

## **🔐 What is VPN?**

- **VPN (Virtual Private Network)** creates a secure private network over the Internet.
- It connects different office branches or remote users to a company's main office.
- Users can access shared resources as if they were physically present in the main office.
- It is an economical solution because it uses existing Internet infrastructure.

## **🛡️ Why Do We Need VPN?**

- TCP/IP delivers packets but does not ensure that all data is protected from disclosure or modification.
- VPN protects network traffic by encrypting data.
- It provides:
  - 🔒 **Privacy:** Prevents outsiders from reading data.
  - 🛡️ **Security:** Protects data from unauthorised modification.
- Main requirements:
  1. Internet connectivity.
  2. VPN Server.
  3. VPN Client.

## **🔄 How VPN Works**

1. A VPN client connects to a VPN server.
2. An encrypted connection called a **VPN Tunnel** is established.
3. The VPN client encrypts network traffic.
4. Encrypted traffic travels through the Internet to the VPN server.
5. The VPN server decrypts the traffic and forwards it to the destination.

\- **VPN Tunnel:** A secure, encrypted connection between a VPN client and VPN server.

## **🏢 Types of VPN Connections**

### **1. Branch-to-Branch VPN**

- Connects remote company branches to the main office.
- Devices in remote branches can access shared company resources.
- VPN clients connect to the VPN server at the main branch.

### **2. Remote Access VPN**

- Allows individual remote users to connect to the company's private network.
- Each user connects using a VPN client installed on their device.

## **🌍 Benefits of VPN**

- **🔒 Privacy:** Encrypts Internet traffic so the local ISP cannot easily read its contents.
- **🌐 Hides Public IP:** Websites see the VPN server's public IP instead of the user's actual public IP.
- **📍 Changes Virtual Location:** Connecting to a VPN server in another country makes websites see the VPN server's location.
- **🚫 Bypass Geographical Restrictions:** Can help access region-specific services.
- **🛡️ Secure Communication:** Protects data travelling through the VPN tunnel.

**Example:** If a user connects to a VPN server in Japan, websites may identify the user as connecting from Japan and display Japanese content.

<img width="1407" height="483" alt="image" src="https://github.com/user-attachments/assets/32717a5c-60c4-4d8c-99be-0fff31bdb231" />

## **⚠️ VPN Limitations**

- Not all VPN connections route all Internet traffic through the VPN tunnel.
- Some VPNs only provide access to a private network.
- Some VPN servers may leak the user's actual IP address.
- **DNS Leak Test:** Used to check whether DNS requests are leaking outside the VPN connection.
- VPN usage is illegal or restricted in some countries. Always check local laws and regulations before using one.


-----------------------------------
- 🏢 Two remote branches connect to the main branch using VPN.
- 🔐 **VPN Client** encrypts the data before sending it.
- 🔵 **Blue Lines:** Encrypted data travels through the VPN tunnel.
- 🟢 **Green Lines:** Decrypted data travels inside the main branch network.
- 🖥️ **VPN Server** decrypts the data received from remote branches.

<img width="1048" height="710" alt="image" src="https://github.com/user-attachments/assets/e2f1a3c3-628b-437f-aa2c-255b1253c21a" />

-------------------------
- 👤 Two remote users connect to the main branch using VPN clients.
- 💻 Each VPN client connects **one individual device** (laptop or computer) to the company's private network.
- 🔐 Each device establishes a secure VPN connection with the main branch's VPN server.
<img width="1023" height="668" alt="image" src="https://github.com/user-attachments/assets/b08c159e-ea61-4ce9-8849-8b14adc09f59" />

-------------------------------------

<img width="1472" height="161" alt="image" src="https://github.com/user-attachments/assets/6595c0bd-b1f8-45e2-8b25-a2211da39c66" />

------------------------------

# **📝 Task 8 – Closing Notes**

## **🔐 Three Approaches to Secure Network Traffic**

1. **TLS (Transport Layer Security):**
   - Secures protocols such as HTTP, SMTP and POP3.
   - Protocols secured with TLS usually have an **S (Secure)** added to their names.
   - Examples: HTTPS, SMTPS and POP3S.
2. **SSH (Secure Shell):**
   - Mainly used for secure remote access.
   - Can also transfer files securely and establish secure tunnels.
   - SSH tunnels can protect plaintext protocols such as VNC.
3. **VPN (Virtual Private Network):**
   - Secures network traffic through VPN connections.
   - Commonly used to securely connect two company branches.

## **🧪 Hands-on Challenge**

- The challenge uses a lab machine that starts in **Split-Screen view**.
- If the split-screen view is not visible, the **Show Split View** button can be used.
- The browser is configured to log TLS session keys so encrypted traffic can be decrypted and analysed in Wireshark.
- TLS key logging is enabled using:

```bash
chromium --ssl-key-log-file=~/ssl-key.log
```

- The TLS keys are stored in a file named `ssl-key.log`.
- The packet capture file is named `randy-chromium.pcapng` and is stored in the **Documents** folder.
- Wireshark can use the TLS key log file to decrypt the captured TLS traffic.
- After decryption, the packets become readable, and one of them contains the user's login credentials.

## **❓ Challenge Question**

<img width="1197" height="147" alt="Screenshot 2026-12-31 133026" src="https://github.com/user-attachments/assets/86e29cb4-f70b-4ca1-ac97-a5f5dd5351cc" />
<img width="397" height="137" alt="Screenshot 2026-12-31 133046" src="https://github.com/user-attachments/assets/f582b15f-7580-4b98-b377-1e52ba9e838f" />

---------------------------

Follow these steps in order to decrypt the TLS traffic and find the submitted password.

## **Step 1: Start the Lab Machine**

1. Open the TryHackMe room.
2. Click **Start Lab Machine**.
3. Wait until the machine starts.
4. Open the split-screen view.
5. Open **Wireshark** in the lab machine.

## **Step 2: Open the packet capture file**

1. In Wireshark, click **File → Open**.
2. Navigate to the `Documents` folder.
3. Select `randy-chromium.pcapng`.
4. Click **Open**.

<img width="927" height="805" alt="Screenshot 2026-12-31 134228" src="https://github.com/user-attachments/assets/ae3edab0-6fce-409c-a960-9d490232411d" />

## **Step 3: Open TLS preferences**

Follow these exact steps:

1. Find any packet with protocol **TLSv1.3**.

<img width="917" height="836" alt="Screenshot 2026-12-31 134253" src="https://github.com/user-attachments/assets/7fb11c2f-994b-4f82-9ca3-c4a050c39774" />

2. Right-click that packet.
3. Hover over **Protocol Preferences**.

<img width="923" height="582" alt="Screenshot 2026-12-31 134329" src="https://github.com/user-attachments/assets/7fd4ee26-9552-470c-8323-9b5ef8326570" />

4. Hover over **Transport Layer Security**.

<img width="802" height="567" alt="Screenshot 2026-12-31 134350" src="https://github.com/user-attachments/assets/588ad8f8-bf21-4c13-b2c2-18f826142419" />

5. Click **Open Transport Layer Security preferences...**

## **Step 4: Configure the TLS key log file**

A Wireshark preferences window will open.

1. Find the option **(Pre)-Master-Secret log filename**.

<img width="918" height="433" alt="Screenshot 2026-12-31 134426" src="https://github.com/user-attachments/assets/5810e21b-b6ae-4f5c-ac8e-75394bb43e9f" />

2. Click the **Browse** button next to it.
3. Navigate to the `Documents` folder.
4. Select the file named `ssl-key.log`.
5. Click **Open**.
6. Click **OK** to save the settings.

<img width="922" height="366" alt="Screenshot 2026-12-31 134439" src="https://github.com/user-attachments/assets/1fd1df84-51d6-4620-bc90-bde526a54a68" />


**Why are we doing this?**

The `ssl-key.log` file contains the TLS session keys. Wireshark uses these keys to decrypt the encrypted network traffic.

## **Step 5: Find packet number 366**

<img width="1657" height="703" alt="Screenshot 2026-12-31 134706" src="https://github.com/user-attachments/assets/285580cd-6361-451e-9683-36dad67178bd" />

1. Return to the Wireshark packet list.
2. Locate **Packet No. 366**.
3. Click packet 366.



Important

&#x20;This is the packet identified by TryHackMe's hint.



## **Step 6: Find the password**

1. Double-click packet 366 to open its details.

 Click Decrypted TLS (Application Data) (141 bytes) at the bottom.
2. Check the decoded content in the packet bytes/details.
3. Look for the HTTP POST form data.
4. Find the password field and copy its value.
5. Look for the login request and its submitted credentials.
6. Find the field named `password`.
7. Copy the password value.

<img width="1186" height="615" alt="Screenshot 2026-12-31 134819" src="https://github.com/user-attachments/assets/9a6e336c-bf2f-4add-a47a-8159f67de261" />

Enter the password in the TryHackMe answer box and click **Check**.

<img width="1475" height="173" alt="image" src="https://github.com/user-attachments/assets/1abaec16-63cf-4455-aeab-8121e7e11351" />
