# **Networking Core Protocols 🌐**

# **Task 1: Introduction**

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

----------------------------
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

-------------------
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

HTTP methods define what action the browser requests from the web server.

| Method     | Purpose                                                                | Example                                |
| ---------- | ---------------------------------------------------------------------- | -------------------------------------- |
| **GET**    | Retrieves data from the server.                                        | Fetching an HTML page or image.        |
| **POST**   | Submits new data to the server.                                        | Submitting a form or uploading a file. |
| **PUT**    | Creates a new resource or updates and overwrites existing information. | Creating or replacing a file.          |
| **DELETE** | Deletes a specified resource from the server.                          | Deleting a file.                       |

## **3. HTTP Communication Using Wireshark**

In the given example, Firefox accesses the web server at `10.10.41.192`.

<img width="643" height="692" alt="image" src="https://github.com/user-attachments/assets/f930120e-b44e-4c83-bd76-6ffbd513faa1" />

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

## PRACTICAL HANDS ON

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

---------------------------

# **Task 5: FTP – Transferring Files 📁**

## **1. What Is FTP?**

- **FTP (File Transfer Protocol)** is used to transfer files between a client and a server.
- Unlike HTTP, which is designed to retrieve web pages, FTP is designed specifically for file transfers.
- FTP can achieve higher file-transfer speeds than HTTP when all conditions are equal.
- FTP server listens on **TCP port 21** by default.
- Actual data transfer happens through a **separate connection** from the client to the server.

## **2. Common FTP Commands**

| Command | Purpose                               |
| ------- | ------------------------------------- |
| `USER`  | Enter username                        |
| `PASS`  | Enter password                        |
| `RETR`  | Download a file from server to client |
| `STOR`  | Upload a file from client to server   |
| `LIST`  | Display directory listing on server   |

**Note:** When you type `ls` in the FTP client, it sends the `LIST` command to the FTP server.

## **3. Connecting to an FTP Server**

Connect using the FTP client:

```bash
ftp 10.48.167.221
```
<img width="1230" height="826" alt="Screenshot 2026-12-30 124119" src="https://github.com/user-attachments/assets/e8c00a57-18a2-467c-a740-f78c17f13235" />


### **Login process**

1. Enter username: `anonymous`
2. Password is not required in this example.
3. `230 Login successful` confirms successful login.

### **Important FTP response codes**

| Response | Meaning           |
| -------- | ----------------- |
| `220`    | Server is ready   |
| `331`    | Password required |
| `230`    | Login successful  |
| `226`    | Transfer complete |

## **4. Listing and Downloading Files**

**Step 1: List available files**

```ftp
ls
```

This displays files available on the FTP server.

Example files:

- `coffee.txt`
- `flag.txt`
- `tea.txt`

**Step 2: Switch to ASCII mode**

```ftp
type ascii
```

- Switches FTP transfer mode to ASCII.
- Used here because `coffee.txt` is a text file.

**Step 3: Download a file**

```ftp
get coffee.txt
```

- Downloads `coffee.txt` from the remote FTP server.
- Saves it to the local machine.

**Step 4: Exit FTP**

```ftp
quit
```

Closes the FTP session.

## **5. Understanding the Terminal Output**

| Output                                    | Explanation                                      |
| ----------------------------------------- | ------------------------------------------------ |
| `Connected to 10.48.167.221`              | Connection established                           |
| `220 (vsFTPd 3.0.5)`                      | FTP server greeting and software version         |
| `230 Login successful`                    | Anonymous login succeeded                        |
| `150 Here comes the directory listing`    | Server is preparing the file listing             |
| `226 Directory send OK`                   | Directory listing transfer completed             |
| `200 Switching to ASCII mode`             | ASCII mode enabled                               |
| `150 Opening BINARY mode data connection` | Server is opening a data connection for the file |
| `226 Transfer complete`                   | File transfer completed                          |

**Warning in the output:**

`WARNING! 47 bare linefeeds received in ASCII mode`

This indicates that the file contains line endings that may not have been converted as expected during ASCII-mode transfer. The FTP client warns that the file may not have transferred correctly.

## **6. FTP Communication Using Wireshark**

- Wireshark helps examine the messages exchanged between the FTP client and server.
- **Red:** Client messages.
- **Blue:** Server responses.
- Client commands can differ from the commands sent to the server.
- Example: Typing `ls` in the FTP client sends `LIST` to the server.
- The directory listing and downloaded file are transferred over **separate connections**, not the same connection used for FTP commands.

<img width="772" height="686" alt="Screenshot 2026-12-30 124056" src="https://github.com/user-attachments/assets/ddbff8d2-cfaa-4ad6-9114-174b120b396d" />

------------------------

## HANDS ON PRACTICAL 
Follow these steps on your **TryHackMe AttackBox** to retrieve `flag.txt`.
<img width="1330" height="182" alt="Screenshot 2026-12-30 124139" src="https://github.com/user-attachments/assets/fd313b63-38b9-4616-85ba-0905fa4c8446" />
<img width="447" height="171" alt="Screenshot 2026-12-30 124220" src="https://github.com/user-attachments/assets/87faad6c-97da-4dd4-8a91-a976f7a514f1" />

## **Step 1: Connect to the FTP server**

Open the AttackBox terminal and enter:

```bash
ftp 10.48.167.221
```
<img width="443" height="112" alt="Screenshot 2026-12-30 124724" src="https://github.com/user-attachments/assets/9a101063-5d3e-475e-a6da-92ca7812015c" />

## **Step 2: Login anonymously**

When prompted:

```plaintext
Name (10.48.167.221:...):
```

Enter:

```plaintext
anonymous
```

When it asks for a password, **just press Enter**. Do not type anything.

<img width="390" height="137" alt="Screenshot 2026-12-30 124821" src="https://github.com/user-attachments/assets/3f8c6902-c1dc-4da1-926d-e9824e5dd873" />

Expected result:

```plaintext
230 Login successful.
```

## **Step 3: List available files**

At the `ftp>` prompt, enter:

```ftp
ls
```
<img width="726" height="152" alt="Screenshot 2026-12-30 124905" src="https://github.com/user-attachments/assets/3dbb1dab-ba5a-49ba-8441-4f6b2431879e" />

You should see files including:

- `coffee.txt`
- `flag.txt`
- `tea.txt`

## **Step 4: Download flag.txt**

Enter:

```ftp
get flag.txt
```
<img width="827" height="152" alt="Screenshot 2026-12-30 124927" src="https://github.com/user-attachments/assets/cf4fba31-7c4b-4af5-9fff-4897ea04a928" />


This downloads `flag.txt` from the FTP server to your AttackBox.

## **Step 5: Exit the FTP client**

```ftp
quit
```
<img width="202" height="46" alt="Screenshot 2026-12-30 124940" src="https://github.com/user-attachments/assets/565effc0-e6fd-4e65-9e3b-e18c1e484e9c" />

## **Step 6: Read the downloaded flag**

Now run this in the normal terminal:

```bash
cat flag.txt
```
<img width="421" height="87" alt="Screenshot 2026-12-30 124958" src="https://github.com/user-attachments/assets/742401a7-f452-4233-b789-b8421e66ef34" />

Final step

The terminal will display the flag, usually in the format:

```plaintext
THM{...}
```

**Copy the exact flag and paste it into the TryHackMe answer box.**

<img width="1087" height="137" alt="image" src="https://github.com/user-attachments/assets/7b9b9c90-14b7-4139-bbc9-665aa1ca50d2" />

---------------------

# **Task 6: SMTP – Sending Email 📧**

## **1. What Is SMTP?**

- **SMTP (Simple Mail Transfer Protocol)** is used for sending emails.
- It defines how:
  - A mail client communicates with a mail server.
  - One mail server communicates with another mail server.
- SMTP server listens on **TCP port 25** by default.

**Simple analogy:** Sending an email using SMTP is similar to sending a package through a post office:

1. Greet the employee.
2. Tell them the recipient's address.
3. Provide the sender's information.
4. Hand over the package.

Similarly, SMTP uses commands to send an email.

## **2. Common SMTP Commands**

| Command     | Purpose                                                                 |
| ----------- | ----------------------------------------------------------------------- |
| `HELO`      | Initiates an SMTP session.                                              |
| `EHLO`      | Initiates an SMTP session (extended version of HELO).                   |
| `MAIL FROM` | Specifies the sender's email address.                                   |
| `RCPT TO`   | Specifies the recipient's email address.                                |
| `DATA`      | Indicates that the client will begin sending the email content.         |
| `.`         | A single dot on a separate line indicates the end of the email message. |
| `QUIT`      | Ends the SMTP session.                                                  |

## **3. Sending an Email Using Telnet**

SMTP communication can be understood by manually connecting to the server using Telnet.

### **Step 1: Connect to the SMTP server**

```bash
telnet MACHINE_IP 25
```
<img width="1222" height="682" alt="Screenshot 2026-12-30 133545" src="https://github.com/user-attachments/assets/0641a8c6-c31a-4318-a5ad-05a76c96d222" />

\- Connects to the mail server using TCP port 25.

### **Step 2: Initiate the SMTP session**

```smtp
HELO client.thm
```

- Introduces the client to the SMTP server.
- The server responds with `250`, indicating success.

### **Step 3: Specify the sender**

```smtp
MAIL FROM: <user@client.thm>
```

\- Specifies the sender's email address.

### **Step 4: Specify the recipient**

```smtp
RCPT TO: <strategos@server.thm>
```

\- Specifies the recipient's email address.

### **Step 5: Start sending the email**

```smtp
DATA
```

- Tells the server that the email content will follow.
- Server responds with `354`, asking the client to enter the message.

### **Step 6: Enter the email content**

```plaintext
From: user@client.thm
To: strategos@server.thm
Subject: Telnet email

Hello. I am using telnet to send you an email!
```

### **Step 7: End the email message**

Enter a single dot (`.`) on a separate line:

```smtp
.
```

- Indicates that the email message is complete.
- Server responds with `250 OK` when it accepts the message.

### **Step 8: Close the connection**

```smtp
QUIT
```

- Ends the SMTP session.
- Server responds with `221` before closing the connection.

## **4. Understanding SMTP Response Codes**

| Response code | Meaning                                   |
| ------------- | ----------------------------------------- |
| `220`         | SMTP server is ready.                     |
| `250`         | Requested action completed successfully.  |
| `354`         | Server is ready to receive email content. |
| `221`         | Server is closing the connection.         |

## **5. SMTP Communication Using Wireshark**

- Wireshark captures and displays messages exchanged between the SMTP client and server.
- **Red:** Client messages.
- **Blue:** Server responses.
- It helps us understand the SMTP commands exchanged behind the scenes when an email is sent.

<img width="773" height="582" alt="Screenshot 2026-12-30 133612" src="https://github.com/user-attachments/assets/5f6a6d7f-9a92-49f4-a95a-cacf4d294503" />

## **6. Other Email Protocols**

After understanding HTTP, FTP and SMTP, it becomes easier to understand other text-based email protocols:

- **POP3:** Used to retrieve emails from a mail server.
- **IMAP:** Used to access and manage emails on a mail server.

<img width="1263" height="260" alt="Screenshot 2026-12-30 133639" src="https://github.com/user-attachments/assets/f7069b79-ccb4-4900-89b5-13fffe52e2bb" />

------------------

# **Task 7: POP3 – Receiving Email 📩**

## **1. What Is POP3?**

- **POP3 (Post Office Protocol version 3)** allows an email client to communicate with a mail server and retrieve email messages.
- Email clients generally use:
  - **SMTP:** To send emails.
  - **POP3:** To retrieve emails.

**Simple analogy:**

<img width="520" height="545" alt="Screenshot 2026-12-30 134440" src="https://github.com/user-attachments/assets/72ec866a-5290-4e7a-925b-7f609f503c91" />

- SMTP is like handing your letter to the post office to send it.
- POP3 is like checking your personal mailbox to collect received letters.

## **2. Common POP3 Commands**

| Command                 | Purpose                                                       |
| ----------------------- | ------------------------------------------------------------- |
| `USER <username>`       | Identifies the user.                                          |
| `PASS <password>`       | Provides the user's password.                                 |
| `STAT`                  | Requests the number of messages and their total size.         |
| `LIST`                  | Lists all messages and their individual sizes.                |
| `RETR <message_number>` | Retrieves the specified email message.                        |
| `DELE <message_number>` | Marks a message for deletion.                                 |
| `QUIT`                  | Ends the POP3 session and applies changes, such as deletions. |

## **3. Connecting to POP3 Using Telnet**

- POP3 server listens on **TCP port 110** by default.
- We can use Telnet to connect to the POP3 server and manually execute commands.

### **Step 1: Connect to the POP3 server**

```bash
telnet MACHINE_IP 110
```
<img width="852" height="910" alt="Screenshot 2026-12-30 134530" src="https://github.com/user-attachments/assets/28acade5-7f09-489a-9f6c-e55c9bd7835f" />

- Connects to the POP3 server using TCP port 110.
- Server responds with a welcome message:

```plaintext
+OK [XCLIENT] Dovecot (Ubuntu) ready.
```

### **Step 2: Authenticate with the server**

The example session starts with:

```plaintext
AUTH
+OK
PLAIN
.
```

Then enter the username:

```plaintext
USER strategos
```

Enter the password:

```plaintext
PASS <password>
```

Successful login response:

```plaintext
+OK Logged in.
```

### **Step 3: Check the number of emails**

```plaintext
STAT
```

Output:

```plaintext
+OK 3 1264
```

This means:

- `3` = Total number of email messages.
- `1264` = Total size of all messages in octets (bytes).

### **Step 4: List all available emails**

```plaintext
LIST
```

Output:

```plaintext
+OK 3 messages:
1 407
2 412
3 445
.
```

This displays three messages and their respective sizes:

| Message number | Size (octets) |
| -------------- | ------------- |
| 1              | 407           |
| 2              | 412           |
| 3              | 445           |

### **Step 5: Retrieve an email**

```plaintext
RETR 3
```

- Retrieves email number 3.
- The server returns the complete email content.

Example email details:

```plaintext
From: user@client.thm
To: strategos@server.thm
Subject: Telnet email

Hello. I am using telnet to send you an email!
```

This is the email sent in the previous SMTP task.

### **Step 6: Close the POP3 session**

```plaintext
QUIT
```

Output:

```plaintext
+OK Logging out.
```

- Ends the POP3 session.
- Applies pending changes, such as message deletions.

## **4. POP3 Communication Using Wireshark**

- Wireshark captures the communication between the POP3 client and server.
- **Red:** Commands sent by the client.
- **Blue:** Responses sent by the server.

<img width="623" height="717" alt="Screenshot 2026-12-30 134548" src="https://github.com/user-attachments/assets/daf78eec-b3fa-4da8-b3e7-8487f711b640" />

<img width="926" height="230" alt="Screenshot 2026-12-30 135710" src="https://github.com/user-attachments/assets/f2b15eb2-47e9-4a09-bf89-221e60dada6a" />

Security risk

**POP3 traffic can expose passwords.**

- Someone capturing network packets can intercept the exchanged traffic.
- They can read the commands and responses, including passwords sent during authentication.
- This makes unencrypted POP3 communication insecure.

-----------------------

## HANDS ON PRACTICAL 

<img width="897" height="147" alt="Screenshot 2026-12-30 135209" src="https://github.com/user-attachments/assets/4dfa40c7-14c8-434b-ac06-864e5654bde4" />
<img width="897" height="76" alt="Screenshot 2026-12-30 135229" src="https://github.com/user-attachments/assets/0ac535df-761f-45f4-99d9-7949d0ba2d8f" />

--------------------
Follow these steps in your **TryHackMe AttackBox terminal** to retrieve the flag from the fourth email.

## **Step 1: Connect to the POP3 server**

```bash
telnet MACHINE_IP 110
```
<img width="632" height="207" alt="Screenshot 2026-12-30 135330" src="https://github.com/user-attachments/assets/bbd6fe83-22d2-4cec-9145-9411892803bc" />


Port `110` is the default POP3 port.

## **Step 2: Enter the username**

At the POP3 prompt, type:

```plaintext
USER linda
```

<img width="228" height="61" alt="Screenshot 2026-12-30 135354" src="https://github.com/user-attachments/assets/93b8826e-585e-41e1-b977-2fb647ab3d00" />


## **Step 3: Enter the password**

```plaintext
PASS Pa$$123
```

<img width="240" height="58" alt="Screenshot 2026-12-30 135425" src="https://github.com/user-attachments/assets/061a7f01-c8cc-48ae-a344-a3e1566075ec" />


## **Step 4: Check the available messages**

```plaintext
STAT
```
<img width="153" height="56" alt="Screenshot 2026-12-30 135445" src="https://github.com/user-attachments/assets/79d6ff0c-dbe5-4bb1-8fe5-995dba212463" />


This shows the total number of messages and their combined size.

## **Step 5: List the messages**

```plaintext
LIST
```

<img width="220" height="182" alt="Screenshot 2026-12-30 135503" src="https://github.com/user-attachments/assets/7588195e-74cd-402c-8273-39f447518eda" />

This displays all available messages with their message numbers and sizes.

## **Step 6: Retrieve the fourth message**

```plaintext
RETR 4
```
<img width="447" height="140" alt="Screenshot 2026-12-30 135518" src="https://github.com/user-attachments/assets/06b0aa5c-a11a-4361-a5e2-6af3bb3253f9" />

Important

The server will display the complete contents of the fourth email.

**Look through the email content for the flag**, usually in this format:

```plaintext
THM{...}
```

<img width="877" height="565" alt="Screenshot 2026-12-30 135537" src="https://github.com/user-attachments/assets/a0774c42-ec8c-4d05-a111-90b3fb74c476" />

## **Step 7: Exit POP3**

```plaintext
QUIT
```

<img width="463" height="113" alt="Screenshot 2026-12-30 135602" src="https://github.com/user-attachments/assets/d3012c77-8d81-4d80-92c9-e1166bec8b0d" />

---------------------
**Answer:** Copy the exact `THM{...}` flag displayed after executing `RETR 4` and submit it on TryHackMe.

<img width="917" height="216" alt="Screenshot 2026-12-30 135617" src="https://github.com/user-attachments/assets/71a69ce5-6735-4073-a6cf-89b19332003f" />

---------------

# **Task 8: IMAP – Synchronizing Email 📧**

## **1. What Is IMAP?**

- **IMAP (Internet Message Access Protocol)** allows email clients to access and synchronize emails stored on a mail server.
- It is useful when checking emails from multiple devices, such as a desktop, laptop or smartphone.
- IMAP synchronizes changes made to emails, including:
  - Read messages.
  - Moved messages.
  - Deleted messages.

**Simple analogy:**

Imagine checking your email on your laptop and smartphone.

If you read an email on your laptop, it will also appear as read on your smartphone. This synchronization is possible through IMAP.

## **2. Difference Between POP3 and IMAP**

| POP3                                               | IMAP                                              |
| -------------------------------------------------- | ------------------------------------------------- |
| Downloads emails to the local client.              | Keeps emails on the server and synchronizes them. |
| May delete emails from the server after retrieval. | Emails generally remain on the server.            |
| Suitable when using one device.                    | Suitable when using multiple devices.             |
| Minimizes server storage usage.                    | Generally uses more server storage.               |

## **3. Common IMAP Commands**

| Command                                | Purpose                                       |
| -------------------------------------- | --------------------------------------------- |
| `LOGIN <username> <password>`          | Authenticates the user.                       |
| `SELECT <mailbox>`                     | Selects the mailbox folder to work with.      |
| `FETCH <mail_number> <data_item_name>` | Retrieves specified email information.        |
| `MOVE <sequence_set> <mailbox>`        | Moves specified messages to another mailbox.  |
| `COPY <sequence_set> <data_item_name>` | Copies specified messages to another mailbox. |
| `LOGOUT`                               | Logs out from the IMAP server.                |

**Example:**

```imap
FETCH 3 BODY[]
```

Fetches message number 3, including its header and body.

## **4. Connecting to an IMAP Server Using Telnet**

- IMAP server listens on **TCP port 143** by default.
- We can use Telnet to connect to the server and manually execute IMAP commands.

### **Step 1: Connect to the IMAP server**

```bash
telnet MACHINE_IP 143
```

<img width="1025" height="853" alt="Screenshot 2026-12-30 141254" src="https://github.com/user-attachments/assets/0aec899d-cd04-4ece-8d1e-d54f4b218647" />

- Connects to the IMAP server through TCP port 143.
- The server responds with a welcome message.

### **Step 2: Login to the server**

```imap
A LOGIN strategos
```

- `LOGIN` authenticates the user.
- `strategos` is the username in the example.
- `A` is a command tag used to identify the command and its response.

Successful response:

```plaintext
A OK Logged in
```

### **Step 3: Select the inbox**

```imap
B SELECT inbox
```

- Selects the inbox folder.
- Allows us to access messages stored in the inbox.

Important server responses:

| Response            | Meaning                                             |
| ------------------- | --------------------------------------------------- |
| `* 4 EXISTS`        | Four messages exist in the inbox.                   |
| `* 0 RECENT`        | No recent messages.                                 |
| `* OK [UNSEEN 2]`   | First unseen message is message number 2.           |
| `B OK [READ-WRITE]` | Inbox selected successfully with read-write access. |

### **Step 4: Fetch an email**

```imap
C FETCH 3 BODY[]
```

- `FETCH` retrieves an email.
- `3` specifies message number 3.
- `BODY[]` retrieves the complete message, including its header and body.

The server displays details such as:

- Sender (`From`)
- Recipient (`To`)
- Subject
- Email content

Example:

```plaintext
From: user@client.thm
To: strategos@server.thm
Subject: Telnet email

Hello. I am using telnet to send you an email!
```

### **Step 5: Logout**

```imap
D LOGOUT
```

- Logs out from the IMAP server.
- Closes the session.

## **5. Understanding IMAP Communication Using Wireshark**

- Wireshark captures the communication between the IMAP client and server.
- **Red:** Commands sent by the client.
- **Blue:** Responses sent by the server.
- In the given example, the client sends four commands:
  1. `LOGIN`
  2. `SELECT`
  3. `FETCH`
  4. `LOGOUT`

<img width="852" height="775" alt="Screenshot 2026-12-30 141233" src="https://github.com/user-attachments/assets/98da2a1b-ee52-468b-b689-cadeece0ddb7" />

The server responds to each command with the relevant information.

<img width="1421" height="185" alt="Screenshot 2026-12-30 141317" src="https://github.com/user-attachments/assets/50662c16-cc9d-4c7d-ac97-3cad9d533690" />

-------------------------------

# **Task 9: Conclusion 🌐**

## **1. Protocols Covered in This Room**

In this room, we studied the following fundamental networking protocols:

| Protocol | Full Form                        | Main Purpose                                              |
| -------- | -------------------------------- | --------------------------------------------------------- |
| DNS      | Domain Name System               | Resolves domain names into IP addresses.                  |
| HTTP     | Hypertext Transfer Protocol      | Transfers web pages and web content.                      |
| FTP      | File Transfer Protocol           | Transfers files between systems.                          |
| SMTP     | Simple Mail Transfer Protocol    | Sends emails.                                             |
| POP3     | Post Office Protocol version 3   | Retrieves emails from a mail server.                      |
| IMAP     | Internet Message Access Protocol | Accesses and synchronizes emails across multiple devices. |

## **2. What We Learned**

- How domain names are resolved into IP addresses using DNS.
- How web pages are requested and delivered using HTTP.
- How files are uploaded and downloaded using FTP.
- How emails are sent using SMTP.
- How emails are retrieved using POP3.
- How emails are accessed and synchronized using IMAP.

## **3. Understanding Protocols Behind the GUI**

One important objective of this room was to understand how networking protocols work **behind graphical user interfaces (GUI)**.

Using tools like **Telnet and Wireshark**, we explored the actual commands and responses exchanged between clients and servers instead of relying only on graphical applications.

This helps us understand how network communication works internally.

### The table below summarizes the default port numbers of the protocols we have covered so far.

<img width="1090" height="660" alt="Screenshot 2026-12-30 141538" src="https://github.com/user-attachments/assets/71ed2aec-161f-46aa-9399-6ac4e7d0671f" />
