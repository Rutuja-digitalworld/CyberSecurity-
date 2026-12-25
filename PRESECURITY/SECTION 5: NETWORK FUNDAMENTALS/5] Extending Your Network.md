# **Task 1 – Introduction to Port Forwarding**

## **1. What is Port Forwarding?**

**Port Forwarding** is a networking technique used to make applications and services inside a private network accessible over the Internet.

Without port forwarding, applications and services such as web servers are generally accessible only to devices within the same local network (intranet).

## **2. How Port Forwarding Works**

Consider a network where:

- A server has the private IP address `192.168.1.10`.
- The server runs a web server on port `80`.
- Only the other two computers within the same network can access this web server.

This is known as an **intranet**, where resources are accessible within a private network.
<img width="587" height="663" alt="image" src="https://github.com/user-attachments/assets/0093873d-863c-4279-a359-8a9dad0f5ffa" />

## **3. Making a Web Server Publicly Accessible**

If the network administrator wants the website to be accessible to the public over the Internet, they must configure **port forwarding** on the network router.

With port forwarding:

- The router forwards incoming traffic from a specific external port to the correct internal device and port.
- The web server running at `192.168.1.10` on port `80` becomes accessible from outside the local network.
- Devices on Network #2 can access the web server using Network #1's public IP address: `82.62.51.70`.

## **4. Port Forwarding vs Firewall**

Port forwarding and firewalls are different networking concepts.

| Port Forwarding                                                           | Firewall                                                  |
| ------------------------------------------------------------------------- | --------------------------------------------------------- |
| Forwards incoming traffic to a specific device and port inside a network. | Determines whether network traffic is allowed or blocked. |
| Makes internal services accessible from outside the network.              | Controls traffic travelling across network ports.         |
| Configured on the network router.                                         | Can be implemented on routers, servers and other devices. |

**Important:** Port forwarding opens a specific path for incoming traffic, but a firewall determines whether traffic can travel through that path.

## **5. Where is Port Forwarding Configured?**

<img width="967" height="455" alt="image" src="https://github.com/user-attachments/assets/d8d15929-c703-4152-a9cc-043b43e7cf44" />

Port forwarding is configured on the **router of a network**.

The router manages incoming traffic and forwards it to the correct internal device based on the configured port forwarding rules.

## **Remember**

- Port forwarding allows external devices to access services inside a private network.
- A web server commonly runs on port `80` for HTTP.
- Private IP address: `192.168.1.10`
- Public IP address: `82.62.51.70`
- Port forwarding is configured on the router.
- Firewalls control whether traffic is allowed or blocked.

<img width="1262" height="163" alt="image" src="https://github.com/user-attachments/assets/77371f19-4509-4f6c-bda0-7f9c94bd95d7" />

-------------------------------

# **Task 2 – Firewalls 101**
<img width="277" height="227" alt="image" src="https://github.com/user-attachments/assets/d54a796c-9894-4fb4-bb5d-1455bb83b690" />

## **1. What is a Firewall?**

A **Firewall** is a security device or software within a network that determines which network traffic is allowed to enter or leave.

It acts like **border security for a network**, protecting it from unwanted or unauthorized traffic.

A firewall can:

- **Accept:** Allow network traffic.
- **Deny:** Block network traffic.

## **2. Factors Used by a Firewall**

An administrator can configure firewall rules based on the following factors:

| Factor      | Description                                                |
| ----------- | ---------------------------------------------------------- |
| Source      | Where is the traffic coming from?                          |
| Destination | Where is the traffic going?                                |
| Port        | Which port is the traffic targeting? For example, port 80. |
| Protocol    | Which protocol is being used? TCP, UDP or both?            |

## **3. Packet Inspection**

Firewalls perform **packet inspection** to examine network packets and determine whether they should be allowed or blocked.

They check packet information against configured firewall rules.

## **4. Types of Firewalls**

Firewalls can be hardware devices or software applications.

Examples:

- Dedicated hardware firewalls – commonly used in large business networks.
- Residential routers – commonly used in homes.
- Snort – a software-based network security tool.

There are two primary categories covered in this task:

## **5. Stateful vs Stateless Firewall**

| Stateful Firewall                                                                 | Stateless Firewall                                                                        |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Uses information from the entire connection to make decisions.                    | Uses a static set of rules to inspect individual packets.                                 |
| Determines device behaviour based on the complete connection.                     | Checks whether each packet matches predefined rules.                                      |
| Uses more resources because decision-making is dynamic.                           | Uses fewer resources than stateful firewalls.                                             |
| If a connection from a host is identified as bad, it can block the entire device. | A bad packet does not necessarily mean the entire device will be blocked.                 |
| Can inspect connection behaviour, such as the TCP handshake.                      | Does not track the entire connection.                                                     |
| Useful for monitoring connection behaviour.                                       | Useful when handling large amounts of traffic from a set of hosts, such as a DDoS attack. |

## **6. Examples**

**Stateful Firewall:**

Suppose a computer establishes a TCP connection but behaves suspiciously during the connection.

A stateful firewall examines the connection's overall behaviour and can block the entire device if the connection is identified as bad.

**Stateless Firewall:**

Suppose a computer sends a packet that violates a predefined firewall rule.

The firewall blocks that particular packet. However, it does not necessarily block all traffic from that computer.

**Remember:** Stateful = Tracks the connection. Stateless = Checks individual packets.

<img width="1246" height="392" alt="image" src="https://github.com/user-attachments/assets/df9a6cda-3836-4c41-9c7d-ca1632cf4eb6" />

-----------------------------
# TASK 3: PRACTICAL - FIREWALL 

Deploy the static site attached to this task.

Malicious traffic are marked as the packets in red. The legitimate traffic are the packets marked green. The protocol you need to block is port 80. Configure the firewall to prevent the malicious packets from reaching the web sever 203.0.110.1.

<img width="917" height="857" alt="Screenshot 2026-12-25 002621" src="https://github.com/user-attachments/assets/58ab965b-f63b-4431-8cd7-20f5a1e2abda" />

## **Practical: Configure Firewall Rules**

**Objective:** Block malicious traffic from reaching the web server `203.0.110.1` while allowing legitimate traffic.

### **Step-by-step Instructions**

**Step 1.** Open the TryHackMe task and click **Start Simulation**.

**Step 2.** The Firewall Rules page will appear.

**Step 3.** Add a new firewall rule with the following details:

<img width="581" height="233" alt="image" src="https://github.com/user-attachments/assets/a0705694-30b3-4fa9-be5a-333de6885be6" />

<img width="847" height="788" alt="Screenshot 2026-12-25 002938" src="https://github.com/user-attachments/assets/03c2aaa5-7f5f-49fa-914c-49f952b870d7" />

| Field          | Value           |
| -------------- | --------------- |
| Source IP      | `198.51.100.34` |
| Destination IP | `203.0.110.1`   |
| Port           | `80`            |
| Action         | `DROP`          |

**Step 4.** Click the button to add/apply the firewall rule.

**Step 5.** Verify that:

- Red packets (malicious traffic) are blocked.
- Green packets (legitimate traffic) are allowed.

Expected Result

### **Important: What does DROP mean?**

**DROP** means silently discarding a packet without forwarding it to its destination.

**Remember:** Block only the attacker's IP address `198.51.100.34` on port `80`, not all traffic on port 80. This ensures legitimate website traffic is not blocked.
<img width="896" height="803" alt="Screenshot 2026-12-25 002819" src="https://github.com/user-attachments/assets/1ed34f74-2402-4dde-bd08-7dcdcf8d1ede" />

------------------------------

# **Task 4 – VPN Basics**

## **1. What is a VPN?**

**VPN (Virtual Private Network)** is a technology that allows devices on separate networks to communicate securely by creating a dedicated path over the Internet called a **tunnel**.

Devices connected through this tunnel form their own private network.

<img width="753" height="538" alt="image" src="https://github.com/user-attachments/assets/24c17979-0ced-4c9f-a1db-8713d02d32d1" />

## **2. How Does a VPN Work?**

Normally, devices on separate networks cannot directly communicate with each other.

A VPN creates a secure connection between these networks, allowing their devices to communicate.

**Example:**

Consider a company with two offices:

- Network #1 – Office #1
- Network #2 – Office #2
- Network #3 – Devices connected through a VPN

Devices in Network #3 are still part of Network #1 and Network #2, but they also form a separate private network through the VPN.

Only devices connected through this VPN can communicate over Network #3.

## **3. Benefits of VPN**

| Benefit                                   | Description                                                                                                                                             |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connects different geographical locations | Connects offices in different locations and allows employees to access shared resources such as servers and infrastructure.                             |
| Privacy                                   | Uses encryption to protect data so that unauthorized people cannot easily understand or read it.                                                        |
| Protection on Public Wi-Fi                | Helps protect data from being viewed by others when using public Wi-Fi networks.                                                                        |
| Anonymity                                 | Helps hide your original network traffic from your ISP and other intermediaries. It can help journalists and activists protect their online activities. |

**Important:** The level of anonymity depends on the VPN provider's privacy practices. A VPN that logs your browsing history does not provide complete privacy.

## **4. How TryHackMe Uses VPN**

TryHackMe uses a VPN to securely connect users to its vulnerable machines without making those machines directly accessible over the public Internet.

Benefits:

- Allows users to securely interact with TryHackMe machines.
- Prevents ISPs from mistaking lab activity for attacks against publicly accessible machines.
- Keeps vulnerable machines protected from direct Internet access.

## **5. VPN Technologies**

There are different technologies used to establish VPN connections.

| VPN Technology | Full Form                         | Description                                                                                                                                                          |
| -------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PPP            | Point-to-Point Protocol           | Used by PPTP for authentication and encryption of data. It uses a private key and public certificate, which must match for a connection. PPP itself is non-routable. |
| PPTP           | Point-to-Point Tunneling Protocol | Allows PPP data to travel across networks. It is easy to set up and supported by most devices, but provides weak encryption compared to alternatives.                |
| IPSec          | Internet Protocol Security        | Encrypts data using the existing IP framework. It is more difficult to configure but provides strong encryption and is supported on many devices.                    |

**Remember:** VPN = Secure tunnel + Encrypted communication + Private network.

<img width="1265" height="252" alt="image" src="https://github.com/user-attachments/assets/8d3bff71-e306-403a-8197-b3af9b7e1871" />

---------------------------------

# **Task 5 – LAN Networking Devices**
<img width="907" height="287" alt="image" src="https://github.com/user-attachments/assets/47089eb0-37e0-494d-9088-a723198d50d9" />

## **1. What is a Router?**

A **Router** is a networking device responsible for connecting different networks and transferring data between them.

It uses a process called **Routing** to find the path through which data should travel to reach its destination.

- Routers operate at **Layer 3 (Network Layer)** of the OSI model.
- They use IP addresses to route packets between networks.
- Routers provide an interface (website or console) where administrators can configure settings such as port forwarding and firewall rules.

## **2. What is Routing?**

**Routing** is the process of transferring data across different networks by selecting an appropriate path.

When multiple paths are available, routers select the most optimal path based on factors such as:

1. **Shortest Path:** Which path has the shortest distance?
2. **Reliability:** Which path is more reliable?
3. **Speed:** Which path uses a faster medium, such as copper or fibre?

Different routing protocols help determine which path should be selected.

## **3. What is a Switch?**

A **Switch** is a dedicated networking device used to connect multiple devices within a network.

- Switches connect devices using Ethernet cables.
- They can connect multiple devices, typically from 3 to 63 as mentioned in the task.
- Switches operate at **Layer 2 and Layer 3** of the OSI model.

<img width="441" height="780" alt="image" src="https://github.com/user-attachments/assets/91bfe90f-6faf-432a-b9dc-6082025f7340" />

There are two main types of switches:

### **A. Layer 2 Switch**

- Operates at Layer 2 (Data Link Layer).
- Uses **MAC addresses** to forward frames to the correct devices.
- Sends frames only to the intended destination device.
- Does not perform Layer 3 routing.

### **B. Layer 3 Switch**

- Operates at both Layer 2 and Layer 3.
- Performs the functions of a Layer 2 switch.
- Forwards frames using MAC addresses.
- Can also route packets between different networks using IP addresses.
- Performs some of the responsibilities of a router.

## **4. VLAN (Virtual Local Area Network)**

**VLAN** stands for **Virtual Local Area Network**.

It is a technology that allows devices within the same physical network to be logically separated into different virtual networks.

<img width="600" height="607" alt="image" src="https://github.com/user-attachments/assets/f7f216c4-a1d8-47b2-896f-f807db9384eb" />

**Benefits of VLAN:**

- Provides network separation.
- Improves security.
- Allows administrators to control communication between different groups of devices.
- Devices can share resources such as an Internet connection while remaining logically separated.

### **Example**

Consider a company with two departments:

- Sales Department
- Accounting Department

Both departments are connected to the same Layer 3 switch.

Using VLANs, the administrator can separate these departments into different virtual networks.

| Department            | IP Address    |
| --------------------- | ------------- |
| Sales Department      | `192.168.1.1` |
| Accounting Department | `192.168.2.1` |

Both departments can access the Internet, but they cannot communicate directly with each other because of the network separation and configured rules.

## **5. Router vs Switch**

| Router                                            | Switch                                                |
| ------------------------------------------------- | ----------------------------------------------------- |
| Connects different networks.                      | Connects multiple devices within a network.           |
| Operates at Layer 3.                              | Can operate at Layer 2 or Layer 3.                    |
| Uses IP addresses for routing.                    | Layer 2 switches use MAC addresses to forward frames. |
| Routes packets between networks.                  | Forwards frames to connected devices.                 |
| Can configure port forwarding and firewall rules. | Connects devices within a LAN.                        |

## **6. Layer 2 Switch vs Layer 3 Switch**

| Layer 2 Switch                  | Layer 3 Switch                                |
| ------------------------------- | --------------------------------------------- |
| Operates at Layer 2.            | Operates at Layer 2 and Layer 3.              |
| Uses MAC addresses.             | Uses MAC addresses and IP addresses.          |
| Forwards frames.                | Forwards frames and routes packets.           |
| Cannot perform Layer 3 routing. | Can route packets between different networks. |

<img width="1248" height="246" alt="image" src="https://github.com/user-attachments/assets/0696fdfa-3729-4349-86ea-64a34e394b2c" />

-------------------------

# Task 6 - Practical - Network Simulator

Deploy the static site attached to this task. And experiment with the network simulator. The simulator will break down every step a packet needs to take to get from point a to b. Try sending a TCP packet from computer1 to computer3 to reveal a flag.

<img width="922" height="830" alt="Screenshot 2026-12-25 004748" src="https://github.com/user-attachments/assets/a033d10f-8c7c-4223-b0ff-dd38bc3df637" />
<img width="567" height="181" alt="Screenshot 2026-12-25 004552" src="https://github.com/user-attachments/assets/a238e245-9d83-47d4-bda3-3cad7f88b256" />

### **Practical Steps – Network Simulator**

1. Deploy the static site and open it in **Chrome or Firefox**.
2. Under **Send Packet**, select:
   - From: `computer1`
   - To: `computer3`
   - Packet Type: `TCP`
   - Data: `hello`
3. Click **Send Packet**.
4. Observe the Network Log for the TCP three-way handshake (SYN, SYN/ACK, ACK).
5. Once the packet is successfully sent, retrieve and submit the flag.

<img width="1252" height="247" alt="image" src="https://github.com/user-attachments/assets/921e9d76-992c-4108-9b0c-423816624bc0" />
