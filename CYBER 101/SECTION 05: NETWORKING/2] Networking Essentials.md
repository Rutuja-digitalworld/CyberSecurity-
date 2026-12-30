# **Networking Essentials 🌐**

## **Task 1: Introduction**

### **1. What Is This Room About?**

This room explains how devices communicate over a network and how data packets reach their destinations.

It covers questions such as:

- How does a computer automatically configure its network settings?
- How many devices and countries can packets pass through before reaching their destination?
- How can multiple home devices access the Internet using a single IP address provided by the ISP?

### **2. Networking Series**

This is the **second room** in a series of four networking rooms:

1. Networking Concepts
2. Networking Essentials
3. Networking Core Protocols
4. Networking Secure Protocols

### **3. Learning Prerequisites**

Before starting this room, you should understand:

- **ISO OSI Model** and its layers.
- **TCP/IP Model** and its layers.
- **Ethernet, IP, and TCP** protocols.

The recommended approach is to complete **Networking Concepts** first.

### **4. Learning Objectives**

This room covers the following networking protocols and technologies:

#### **DHCP (Dynamic Host Configuration Protocol)**

Automatically assigns network settings to devices.

#### **ARP (Address Resolution Protocol)**

Helps identify the MAC address associated with an IP address on a local network.

#### **NAT (Network Address Translation)**

Allows multiple devices to access the Internet using a single public IP address.

#### **ICMP (Internet Control Message Protocol)**

Used for network diagnostics and error reporting.

ICMP topics covered:

- **Ping** – checks whether a device is reachable over a network.
- **Traceroute** – shows the path packets take to reach their destination.

-----------------------------------

# **Task 2: DHCP – Give Me My Network Settings 🌐**

## **1. What Is DHCP?**

**DHCP (Dynamic Host Configuration Protocol)** automatically assigns network settings to devices when they connect to a network.

For example, when you connect your laptop to coffee shop Wi-Fi, DHCP automatically configures its network settings without requiring you to enter them manually.

## **2. Required Network Settings**

To access a network, a device needs at least these three configurations:

1. **IP Address along with Subnet Mask** – Identifies the device and its network.
2. **Router (Gateway)** – Helps send packets outside the local network.
3. **DNS Server** – Resolves domain names into IP addresses.

## **3. Why Do We Need DHCP?**

Manually configuring network settings has limitations.

DHCP provides two main advantages:

- **Automatic Configuration:** Saves time by automatically configuring network settings, especially for mobile devices.
- **Prevents IP Address Conflicts:** Prevents two devices from being configured with the same IP address, which could stop both devices from accessing network resources and the Internet.

Manual configuration is still useful for servers because they are generally expected to use specific IP addresses and remain on the same network.

## **4. DHCP Protocol Details**

- DHCP is an **Application Layer Protocol**.
- It relies on **UDP (User Datagram Protocol)**.
- DHCP Server listens on **UDP port 67**.
- DHCP Client sends from **UDP port 68**.
- Smartphones and laptops use DHCP by default.

## **5. DHCP Process – DORA**

DHCP follows four steps known as **DORA**:

<img width="415" height="432" alt="image" src="https://github.com/user-attachments/assets/03d55f8c-4d48-4574-9c32-192161b8beb4" />


### **1. DHCP Discover**

- The client broadcasts a `DHCPDISCOVER` message.
- It searches for an available DHCP server on the local network.

### **2. DHCP Offer**

- The server responds with a `DHCPOFFER` message.
- It offers an available IP address to the client.

### **3. DHCP Request**

- The client sends a `DHCPREQUEST` message.
- It indicates that it has accepted the offered IP address.

### **4. DHCP Acknowledge**

- The server sends a `DHCPACK` message.
- It confirms that the offered IP address is assigned to the client.

**Remember:** Discover → Offer → Request → Acknowledge.

<img width="841" height="517" alt="image" src="https://github.com/user-attachments/assets/45bf7454-56ea-485c-b9a2-084ddcb7b935" />

--------------------------------------------
## **6. DHCP Packet Capture Analysis**

The following command reads the DHCP packet capture file:

<img width="1231" height="201" alt="image" src="https://github.com/user-attachments/assets/5b11337c-0e99-4438-8c4b-132fba74a5c4" />


### **Command Explanation**

| Command           | Meaning                                            |
| ----------------- | -------------------------------------------------- |
| `tshark`          | Command-line network protocol analyzer.            |
| `-r`              | Reads packets from a capture file.                 |
| `DHCP-G5000.pcap` | Packet capture file.                               |
| `-n`              | Disables network address and port name resolution. |

### **Packet Capture Output**

```plaintext
1  0.000000      0.0.0.0 → 255.255.255.255 DHCP Discover
2  0.013904 192.168.66.1 → 192.168.66.133 DHCP Offer
3  4.115318      0.0.0.0 → 255.255.255.255 DHCP Request
4  4.228117 192.168.66.1 → 192.168.66.133 DHCP ACK
```

In this example, the client receives the IP address **192.168.66.133**.

## **7. Important Observations from DHCP Packets**

### **Why Does the Client Use 0.0.0.0?**

- Initially, the client does not have an IP address.
- Therefore, it uses `0.0.0.0` as its source IP address.
- It sends packets to `255.255.255.255`, the broadcast IP address, to find the DHCP server.

### **Broadcast MAC Address**

In the first and third packets:

- The client sends packets to the broadcast MAC address:\
  `ff:ff:ff:ff:ff:ff`
- This allows the packet to reach devices on the local network.

### **DHCP Offer**

The DHCP server offers an available IP address along with the required network configuration.

It uses the client's destination MAC address to deliver the offer.

## **8. Network Settings Received from DHCP**

After completing the DHCP process, the device receives the configuration required to access the network and Internet.

- **Leased IP Address:** Allows the device to access network resources.
- **Gateway:** Routes packets outside the local network.
- **DNS Server:** Resolves domain names into IP addresses.

<img width="1261" height="372" alt="image" src="https://github.com/user-attachments/assets/0378c614-918d-4a36-8193-402e9d49edb8" />

----------------------------------------
# **Task 3: ARP – Bridging Layer 3 Addressing to Layer 2 Addressing 🌐**

## **1. Why Do We Need ARP?**

When two devices communicate over a network, an **IP packet** is placed inside a **Data Link Layer frame**.

We commonly use two Data Link Layer technologies:

- **Ethernet (IEEE 802.3)**
- **Wi-Fi (IEEE 802.11)**

When one device wants to communicate with another device on the same Ethernet or Wi-Fi network, it needs:

- The destination device's **IP address**.
- The destination device's **MAC address**.

Even if a device knows the target's IP address, it still needs its MAC address to create the correct Data Link Layer frame.

**ARP (Address Resolution Protocol)** helps find the MAC address associated with an IP address.

## **2. What Is a MAC Address?**

A **MAC (Media Access Control) Address** is a 48-bit address used to identify a network interface at the Data Link Layer.

It is usually written in hexadecimal format.

Examples:

```plaintext
7C:DF:A1:D3:8C:5C
44:DF:65:D8:FE:6C
```

Devices do not need to know every other device's MAC address all the time. They need it when communicating with that device on the local network.

## **3. Why Is Knowing the IP Address Not Enough?**

Consider this example:

When your device connects to a network, DHCP provides:

- IP address of the gateway (router).
- IP address of the DNS server.

Your device can now identify these devices using their IP addresses.

However, DHCP does not provide the MAC addresses of the router or DNS server.

To communicate with another device on the same Ethernet network, your device needs its MAC address.

**This is where ARP is used.**

## **4. Ethernet Frame Header**

An IP packet is encapsulated inside an Ethernet frame.

The Ethernet frame header contains three important fields:

1. **Destination MAC Address** – MAC address of the receiving device.
2. **Source MAC Address** – MAC address of the sending device.
3. **Type** – Identifies the protocol carried inside the frame, such as IPv4.

<img width="918" height="525" alt="image" src="https://github.com/user-attachments/assets/8184e0ba-0937-4938-b029-6d6a6dc0084e" />

## **5. How Does ARP Work?**

Consider this example:

- Sender IP: `192.168.66.89`
- Target IP: `192.168.66.1`

The sender knows the target's IP address but does not know its MAC address.

ARP works in two steps:

### **Step 1: ARP Request**

- The sender broadcasts an ARP Request.
- It asks: **Who has 192.168.66.1?**
- The request is sent to the broadcast MAC address:

```plaintext
ff:ff:ff:ff:ff:ff
```

This allows all devices on the local network to receive the request.

### **Step 2: ARP Reply**

- The device having IP address `192.168.66.1` responds.
- It sends its MAC address to the requesting device.

Example:

```plaintext
192.168.66.1 is at 44:df:65:d8:fe:6c
```

Now the sender knows the target's MAC address, and both devices can exchange Data Link Layer frames.

## **6. ARP Packet Capture Using tshark**

Command:

<img width="1225" height="146" alt="image" src="https://github.com/user-attachments/assets/5828258b-a61e-481c-92b1-8321103355fa" />


### **Command Explanation**

| Command      | Meaning                                                                           |
| ------------ | --------------------------------------------------------------------------------- |
| `tshark`     | Command-line network protocol analyzer.                                           |
| `-r`         | Reads packets from a capture file.                                                |
| `arp.pcapng` | Packet capture file.                                                              |
| `-Nn`        | Controls name resolution; `-n` disables network address and port name resolution. |

**Understanding the output:**

- Packet 1: ARP Request asking for the MAC address of `192.168.66.1`.
- Packet 2: ARP Reply providing the MAC address `44:df:65:d8:fe:6c`.

## **7. ARP Packet Capture Using tcpdump**

Another tool used to capture and analyze network packets is `tcpdump`.

<img width="1215" height="142" alt="image" src="https://github.com/user-attachments/assets/5152ad53-d49e-4f4b-90a5-6246fe00ff1b" />

### **Command Explanation**

| Command      | Meaning                                |
| ------------ | -------------------------------------- |
| `tcpdump`    | Captures and analyzes network packets. |
| `-r`         | Reads packets from a file.             |
| `arp.pcapng` | Packet capture file.                   |
| `-n`         | Disables name resolution.              |
| `-v`         | Displays detailed packet information.  |

**Understanding the output:**

- `Request who-has` – Sender is asking for the target's MAC address.
- `Reply ... is-at` – Target is providing its MAC address.

## **8. How Is ARP Encapsulated?**

An important point about ARP:

- ARP Request and ARP Reply are **not encapsulated inside UDP or IP packets**.
- They are encapsulated directly inside an **Ethernet frame**.

This is different from normal IP communication, where an IP packet is carried inside a Data Link Layer frame.

## **9. Which OSI Layer Does ARP Belong To?**
<img width="926" height="535" alt="image" src="https://github.com/user-attachments/assets/16574b75-cd6a-478a-9dff-039745232749" />

There are two viewpoints:

- **Layer 2:** ARP works with MAC addresses.
- **Layer 3:** ARP supports IP communication by helping find the corresponding MAC address.

The important thing to remember is:

**ARP translates Layer 3 addressing (IP address) into Layer 2 addressing (MAC address).**

<img width="1287" height="255" alt="image" src="https://github.com/user-attachments/assets/bcff1927-e42c-441c-b1ce-1cf4cbca1016" />

-------------------------------

# **Task 4: ICMP – Troubleshooting Networks 🌐**

## **1. What Is ICMP?**

**ICMP (Internet Control Message Protocol)** is mainly used for:

- **Network Diagnostics:** Checking whether devices are reachable and troubleshooting network connectivity.
- **Error Reporting:** Reporting problems that occur while sending packets across a network.

Two popular commands use ICMP:

1. `ping`
2. `traceroute` (Linux/UNIX) or `tracert` (Windows).

## **2. Ping – Checking Network Connectivity**
<img width="927" height="682" alt="image" src="https://github.com/user-attachments/assets/5f6bd668-6f61-45a3-b55e-eea33cc35b87" />

The `ping` command checks whether a target device is reachable and measures the **Round-Trip Time (RTT)**.

RTT means the time taken for a packet to travel to the destination and for the reply to return.

### **How Does Ping Work?**

Ping uses two ICMP messages:

**1. ICMP Echo Request**

- Your computer sends an Echo Request to the target.
- ICMP Type: `8`.

**2. ICMP Echo Reply**

- The receiving computer responds with an Echo Reply.
- ICMP Type: `0`.

<img width="935" height="697" alt="image" src="https://github.com/user-attachments/assets/8681d225-d4b2-4910-b102-ed84263653a3" />

### **Ping Command Example**

<img width="1066" height="333" alt="image" src="https://github.com/user-attachments/assets/eb9cf3b2-4ba1-4808-9c26-fe69971f4d9e" />

**Command explanation:**

| Part           | Meaning                         |
| -------------- | ------------------------------- |
| `ping`         | Tests connectivity to a target. |
| `192.168.11.1` | Target IP address.              |
| `-c 4`         | Stops after sending 4 packets.  |

---------------------
### **Understanding the Output**

```plaintext
64 bytes from 192.168.11.1: icmp_seq=1 ttl=63 time=11.2 ms
64 bytes from 192.168.11.1: icmp_seq=2 ttl=63 time=3.81 ms
```

| Field          | Meaning                                     |
| -------------- | ------------------------------------------- |
| `64 bytes`     | Size of the ICMP message.                   |
| `icmp_seq=1`   | ICMP packet sequence number.                |
| `ttl=63`       | Time-to-Live value remaining in the packet. |
| `time=11.2 ms` | Round-trip time.                            |

### **Ping Statistics**

```plaintext
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 3.805/10.596/23.366/7.956 ms
```

- **Packets transmitted:** Total packets sent.
- **Packets received:** Total replies received.
- **Packet loss:** Percentage of packets that did not receive a reply.
- **min:** Minimum RTT.
- **avg:** Average RTT.
- **max:** Maximum RTT.
- **mdev:** Standard deviation of RTT.



Result

`0% packet loss` means all four packets received replies.



### **Why Might Ping Not Receive a Reply?**

Even if a device does not respond to ping, it does not necessarily mean the device is offline.

Possible reasons:

- The target system is switched off.
- A firewall blocks the required packets.
- A firewall along the network path blocks the reply.

## **3. Understanding Ping Packet Size**

On Linux, ping sends **56 bytes of data** by default.

Additional headers:

- ICMP header = 8 bytes.
- IP header = 20 bytes.

Therefore:

\\[ 56 + 8 + 20 = 84\text{ bytes} \\]

That is why the terminal displays:

```plaintext
56(84) bytes of data
```

**Note:** Windows uses 32 bytes of data by default. Packet sizes can differ between tools and captures.

## **4. Traceroute – Discovering the Network Route**

The `traceroute` command discovers the routers that packets pass through while travelling from your computer to a destination.

- Linux/UNIX: `traceroute`
- Windows: `tracert`

For example, it helps identify the network path between your computer and `example.com`.

### **What Is TTL?**

**TTL (Time-to-Live)** is a field in the IP header that limits how many routers a packet can pass through.

- Every router decreases the TTL value by 1.
- When TTL reaches 0, the router drops the packet.
- The router sends an ICMP Time Exceeded message (ICMP Type `11`) back to the sender.

**Important:** TTL counts router hops, not seconds in this context.

## **5. How Does Traceroute Work?**

Traceroute uses TTL to identify routers one by one.

<img width="1177" height="657" alt="image" src="https://github.com/user-attachments/assets/40bf1402-74b5-4585-9fed-950ec313cde5" />


### **Step-by-Step Process**

**Step 1: TTL = 1**

- Traceroute sends the first probe with TTL 1.
- The first router decreases TTL to 0 and drops the packet.
- It sends an ICMP Time Exceeded message.
- Traceroute identifies the first router.

**Step 2: TTL = 2**

- Traceroute sends another probe with TTL 2.
- The packet reaches the second router before TTL becomes 0.
- The second router sends an ICMP Time Exceeded message.
- Traceroute identifies the second router.

**Step 3: TTL = 3**

- The packet travels through three routers before TTL reaches 0.
- The third router responds.

This process continues until the packet reaches the destination.

**In simple words:** Traceroute increases TTL one by one to discover each router along the path.

## **6. Traceroute Command Example**

<img width="1227" height="585" alt="image" src="https://github.com/user-attachments/assets/732b1ade-491a-48ac-badf-1dd63d7bc4ea" />


This command discovers the route from your computer to `example.com`.

### **Understanding the Output Fields**

- `1, 2, 3...` – Hop number (router position).
- IP address – Address of the responding router.
- `ms` – Time taken for the probe and response.
- `* * *` – No response received for the probes.

### **Why Do Some Routers Show&#x20;**`* * *`**?**

Some routers do not respond to traceroute probes or do not send ICMP messages back.

Other possible reasons include ICMP messages being blocked along the path.

Therefore, `* * *` does not necessarily mean the router is not working.

### **Private and Public IP Addresses**

Traceroute may display:

- **Private IP addresses:** Often used by routers within local networks or ISP networks.
- **Public IP addresses:** Used for communication over the Internet.

Public IP addresses may help identify the router's domain name and approximate geographical location.

### **Does the Route Always Remain the Same?**

No. The route can change when you run traceroute again because packets may travel through different network paths.

<img width="1303" height="275" alt="image" src="https://github.com/user-attachments/assets/064ce688-13db-4c57-a7dc-8bd949afa9cc" />

---------------------------------

# **Task 5: Routing 🌐**

## **1. What Is Routing?**
<img width="795" height="672" alt="image" src="https://github.com/user-attachments/assets/3aa477f3-2362-42bb-83a9-ab559cb17f1e" />

**Routing** is the process of finding the path through which data packets travel from a source network to a destination network.

For example, suppose:

- Network 1 wants to communicate with Network 2.
- Network 1 wants to communicate with Network 3.

The Internet uses routers to forward packets between these networks.

But how does a router know which path to choose?

This is where **routing algorithms and routing protocols** come into the picture.

## **2. Why Do We Need Routing?**

The Internet contains millions of routers and billions of devices.

A packet may need to pass through multiple routers before reaching its destination.

Also, there can be more than one possible path between two devices.

<img width="760" height="665" alt="image" src="https://github.com/user-attachments/assets/2eaf5181-b40d-420c-9b62-661346c7aff8" />

For example:

- A mobile user wants to access a web server.
- The packet travels through multiple routers.
- Each router must decide which link to use to forward the packet.
- Routing helps routers choose the appropriate path.

**In simple words:** Routing helps packets find the correct path to reach their destination.

## **3. Routing Protocols**

Routing protocols allow routers to exchange network information and determine suitable paths for sending data.

The four routing protocols covered in this task are:

### **1. OSPF (Open Shortest Path First)**

- Allows routers to share information about network topology.
- Routers exchange updates about connected links and networks.
- Each router builds a map of the network.
- It calculates the most efficient paths to reach destinations.

**Remember:** OSPF = Shares network topology and calculates efficient paths.

### **2. EIGRP (Enhanced Interior Gateway Routing Protocol)**

- It is a Cisco proprietary routing protocol.
- Combines aspects of different routing algorithms.
- Routers share information about reachable networks.
- Considers route costs such as bandwidth and delay.
- Selects efficient paths for data transmission.

**Remember:** EIGRP = Cisco proprietary protocol that considers bandwidth and delay.

### **3. BGP (Border Gateway Protocol)**

- It is the primary routing protocol used on the Internet.
- Allows different networks, such as Internet Service Providers (ISPs), to exchange routing information.
- Establishes paths for data to travel between different networks.
- Helps route data across multiple networks on the Internet.

**Remember:** BGP = Routing between different networks across the Internet.

### **4. RIP (Routing Information Protocol)**

- A simple routing protocol often used in small networks.
- Routers share information about reachable networks.
- Uses the number of hops (routers) to determine the route.
- Selects the route with the fewest hops.

**Remember:** RIP = Chooses routes based on the fewest hops.

## **4. Comparison of Routing Protocols**

| Protocol | Full Form                                  | Main Feature                                              |
| -------- | ------------------------------------------ | --------------------------------------------------------- |
| OSPF     | Open Shortest Path First                   | Shares network topology and calculates efficient paths.   |
| EIGRP    | Enhanced Interior Gateway Routing Protocol | Cisco proprietary; considers bandwidth and delay.         |
| BGP      | Border Gateway Protocol                    | Exchanges routing information between different networks. |
| RIP      | Routing Information Protocol               | Selects routes with the fewest hops.                      |


<img width="1300" height="151" alt="image" src="https://github.com/user-attachments/assets/a2f1f816-f862-4bdf-ab07-cb2987e5abd8" />

-------------------------------------------

# **Task 6: NAT – Network Address Translation 🌐**

## **1. What Is NAT?**

**NAT (Network Address Translation)** allows multiple devices with private IP addresses to access the Internet using **one public IP address**.

- IPv4 supports approximately 4 billion addresses.
- The growing number of Internet-connected devices causes IPv4 address depletion.
- NAT helps conserve public IPv4 addresses.

**Example:** A company with 20 computers can provide Internet access to all of them using one public IP address instead of 20 public IP addresses.

## **2. How Does NAT Work?**

A NAT-supporting router maintains a **translation table** that maps internal and external network addresses.

- **Internal network:** Uses private IP addresses.
- **External network:** Uses public IP addresses.

When a device connects to an Internet server, the router translates its private IP address and port number into a public IP address and a different port number.

## **3. NAT Example**

In the given diagram, multiple devices access the Internet through one router.

<img width="912" height="663" alt="image" src="https://github.com/user-attachments/assets/65ee1156-2d06-4581-b4d2-77b01db857cc" />

# **How NAT Works 🌐**

- **Private IP:** Each device has its own private IP address (e.g., `192.168.0.129`).
- **Router:** Connects all devices to the Internet using one public IP (`212.3.4.5`).
- **NAT Translation:** The router replaces a device's private IP and port with its public IP and a unique port number.
- **NAT Table:** Stores these mappings to identify which device should receive each response.
- **Response:** When a website sends a reply, the router checks the NAT table and forwards it to the correct device.

### **Example**

| Internal (Private)    | External (Public) |
| --------------------- | ----------------- |
| `192.168.0.129:15401` | `212.3.4.5:19273` |
| `192.168.0.137:27912` | `212.3.4.5:32759` |

**Remember:** NAT allows multiple devices to share one public IP address using different port numbers.
## **4. PAT – Port Address Translation**

The method shown in the diagram, where multiple private devices share one public IP address using different port numbers, is commonly called:

- **PAT (Port Address Translation)**
- **NAT Overload**

| NAT Type               | Working                                                                         |
| ---------------------- | ------------------------------------------------------------------------------- |
| Plain NAT (one-to-one) | Maps one private IP address to one public IP address. Ports remain unchanged.   |
| PAT / NAT Overload     | Multiple private IP addresses share one public IP using different port numbers. |

Most home routers use PAT, but people commonly refer to it as NAT.

## **5. NAT Port Limitation**

TCP and UDP port numbers are **16-bit values**.

- A single IP address offers at most **65,535 usable ports**.
- Each active connection through the NAT router needs its own translated port on the public IP.
- Therefore, one public IP address can track roughly **65,000 simultaneous connections**.

This limitation exists regardless of how fast the router is.

<img width="1302" height="285" alt="image" src="https://github.com/user-attachments/assets/b1d8ce68-5d34-4bbe-a032-97029992260c" />

------------------------------

# **Task 7: Closing Notes 🌐**

This room covered five important networking concepts:

- **ICMP:** Used for network troubleshooting (Ping and Traceroute).
- **DHCP:** Automatically assigns network settings to devices.
- **ARP:** Maps IP addresses to MAC addresses.
- **NAT:** Allows multiple devices to share one public IP address.
- **Routing:** Determines the path for data packets to reach their destination.

**Remember:** These protocols form the foundation of a functional network and help devices communicate over the Internet.

## PRACTICAL 

<img width="907" height="847" alt="Screenshot 2026-12-28 015325" src="https://github.com/user-attachments/assets/04fc6c7d-81c6-4c1b-9649-c3abcef545da" />

<img width="891" height="633" alt="Screenshot 2026-12-28 015342" src="https://github.com/user-attachments/assets/fbfb9ea3-d16b-4627-a17d-adda8bc2d396" />

<img width="883" height="663" alt="Screenshot 2026-12-28 015401" src="https://github.com/user-attachments/assets/250896bb-202c-4c6f-a03f-f637f240db50" />

<img width="905" height="672" alt="Screenshot 2026-12-28 015436" src="https://github.com/user-attachments/assets/ebcb3709-7df0-403c-8870-d737c58ccf14" />

<img width="910" height="687" alt="Screenshot 2026-12-28 015452" src="https://github.com/user-attachments/assets/bd3cf5d0-befe-460d-8745-ae40283444a9" />

<img width="917" height="747" alt="Screenshot 2026-12-28 015502" src="https://github.com/user-attachments/assets/e4efd0fb-29af-4cc0-895b-873a8a544908" />

-------------------------------

<img width="1261" height="155" alt="image" src="https://github.com/user-attachments/assets/64e7a747-6823-4191-9db2-190080560d55" />
