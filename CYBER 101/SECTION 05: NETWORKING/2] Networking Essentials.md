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

