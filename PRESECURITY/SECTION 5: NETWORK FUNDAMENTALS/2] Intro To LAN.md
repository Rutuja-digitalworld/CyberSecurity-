# **Task 1: Introducing LAN Topologies**

## **1. LAN Topology**

**Network topology** refers to the design or arrangement of devices in a network.

There are different types of LAN topologies, each with its own advantages and disadvantages.

# **2. Types of LAN Topologies**

## **A. Star Topology**

<img width="735" height="612" alt="image" src="https://github.com/user-attachments/assets/487a3630-47c5-46e2-b35b-df02eaf99577" />

- All devices are individually connected to a central networking device, such as a **switch or hub**.
- Data sent between devices travels through the central device.
- It is the most commonly used topology today because of its reliability and scalability.

**Advantages:**

- Easy to add more devices as network requirements increase.
- Failure of one connected device generally does not affect other devices.
- Centralised connectivity makes network management easier.

**Disadvantages:**

- Requires more cables and dedicated networking equipment.
- More expensive than other topologies.
- As the network grows, maintenance requirements increase.
- More devices can make troubleshooting harder.
- If the central switch or hub fails, connected devices cannot send or receive data.

--------------------------
## **B. Bus Topology**
<img width="745" height="552" alt="image" src="https://github.com/user-attachments/assets/98faea52-2359-477b-a15f-dc91e7fe1480" />

- All devices are connected through a single cable called the **backbone cable**.
- Devices connect to different points along this cable.
- All data travels through the same cable.

**Advantages:**

- Easy to set up.
- Cost-efficient.
- Requires less cabling and dedicated networking equipment.

**Disadvantages:**

- When multiple devices request or send data simultaneously, the network can become slow.
- This creates a **bottleneck**, where too much traffic passes through a limited connection, slowing data transmission.
- Troubleshooting is difficult because all data travels through the same cable.
- There is very little redundancy.
- If the backbone cable breaks, the entire network can stop transmitting and receiving data.

-----------------------------
## **C. Ring Topology**

<img width="657" height="555" alt="image" src="https://github.com/user-attachments/assets/f65c8353-acb8-4e27-b59a-66717dc54b38" />

- Devices are directly connected to each other to form a circular loop.
- Also known as **Token Topology**.
- Data travels in one direction around the loop until it reaches the destination.
- Devices forward data received from other devices along the ring.
- If a device has its own data to send, it sends its own data first before forwarding received data.

**Advantages:**

- Requires less cabling.
- Less dependent on dedicated networking hardware compared to star topology.
- Relatively easy to troubleshoot because data travels in one direction.
- Less prone to bottlenecks than bus topology because large amounts of traffic are not travelling across the network simultaneously.

**Disadvantages:**

- Data may need to pass through multiple devices before reaching its destination.
- Not always an efficient way to transmit data.
- A broken cable or device can cause the entire network to stop functioning.

------------------------------
## **3. Comparison of LAN Topologies**

| Feature            | Star                   | Bus            | Ring            |
| ------------------ | ---------------------- | -------------- | --------------- |
| Structure          | Central device         | Backbone cable | Circular loop   |
| Cost               | High                   | Low            | Low             |
| Scalability        | High                   | Limited        | Limited         |
| Data transmission  | Through central device | Shared cable   | One direction   |
| Main failure point | Central device         | Backbone cable | Cable/device    |
| Troubleshooting    | Can become difficult   | Difficult      | Relatively easy |

----------------------
## **4. What is a Switch?**

<img width="1217" height="666" alt="image" src="https://github.com/user-attachments/assets/1bc929ad-6f94-4957-bb12-1b3ccc2f9866" />

A **switch** is a dedicated networking device used to connect multiple devices within a LAN.

Examples of connected devices:

- Computers
- Printers
- Other Ethernet-enabled devices

**Features of a Switch:**

- Devices connect through the switch's Ethernet ports.
- Common switch port counts include 4, 8, 16, 24, 32 and 64.
- Switches are commonly used in businesses, schools and large networks.
- A switch keeps track of which device is connected to which port.
- When it receives a packet, it forwards it to the intended destination instead of repeating it to every port.

### **Switch vs Hub**

| Switch                               | Hub                                       |
| ------------------------------------ | ----------------------------------------- |
| Sends data to the intended device.   | Repeats data to every connected port.     |
| More efficient.                      | Less efficient.                           |
| Reduces unnecessary network traffic. | Creates more unnecessary network traffic. |

## **5. Connecting Switches and Routers – Redundancy**

Switches and routers can be connected to one another through multiple paths.

**Redundancy** means having alternative paths or resources available if the main path fails.

- Multiple paths improve network reliability.
- If one path goes down, another path can be used.
- This helps prevent network downtime.
- Packets may take longer to travel through an alternative path, potentially reducing overall network performance.
-------------------------------
## **6. What is a Router?**

<img width="1280" height="408" alt="image" src="https://github.com/user-attachments/assets/dba097c3-5b75-423d-9b13-89f2e33cb282" />

A **router** is a networking device responsible for connecting different networks and passing data between them.

**Functions:**

- Connects multiple networks.
- Forwards data between networks.
- Determines suitable paths for data transmission.
- Supports communication between devices on different networks.

### **What is Routing?**

**Routing** is the process of selecting and creating a path for data to travel between networks so that it reaches its destination.

Routing is especially useful when devices have multiple possible paths to communicate.

## **7. Practical Activity**
<img width="337" height="266" alt="image" src="https://github.com/user-attachments/assets/4c012efc-cdf1-4f65-9b30-61c7c2a3eb47" />

The task provides an interactive practical involving the different LAN topologies.

# 1 
<img width="705" height="627" alt="image" src="https://github.com/user-attachments/assets/4facb7bf-1ba9-4689-968e-a4a814f1c4c6" />
<img width="790" height="657" alt="image" src="https://github.com/user-attachments/assets/3c16e65a-9a16-466c-bd89-77bf1611449a" />
<img width="657" height="641" alt="image" src="https://github.com/user-attachments/assets/ce044512-c378-4067-8c7f-a10d78fe74b7" />
<img width="677" height="646" alt="image" src="https://github.com/user-attachments/assets/c9adbe21-6b33-4671-8fbd-73ed5fdc8cde" />
<img width="700" height="636" alt="image" src="https://github.com/user-attachments/assets/d3197625-965f-4d39-908a-4c90be45f83a" />

# 2
<img width="647" height="722" alt="image" src="https://github.com/user-attachments/assets/f2ca7a15-0e14-4ac1-b794-cba3f8c7bc5a" />
<img width="670" height="725" alt="image" src="https://github.com/user-attachments/assets/dfa4e82c-47ac-498a-858e-36c36ef4631c" />
<img width="641" height="730" alt="image" src="https://github.com/user-attachments/assets/afa2dbee-6384-41b0-97b9-f035a5d829b7" />
<img width="657" height="747" alt="image" src="https://github.com/user-attachments/assets/36d9d653-1021-476e-a25d-de29a9d8ffb7" />

# 3
<img width="700" height="847" alt="image" src="https://github.com/user-attachments/assets/475819e5-5474-4e9a-aef3-5a0108ba2321" />
<img width="690" height="847" alt="image" src="https://github.com/user-attachments/assets/8e32cff6-d93f-4c6d-8bfa-1a0963f2eefc" />
<img width="666" height="837" alt="image" src="https://github.com/user-attachments/assets/a106bc1a-07ba-4950-9469-7ea5daaae123" />
<img width="680" height="816" alt="image" src="https://github.com/user-attachments/assets/f1f11783-fdc5-4658-9c95-19adaf761e4e" />

--------------------
<img width="377" height="292" alt="Screenshot 2026-12-24 202805" src="https://github.com/user-attachments/assets/8f35cb64-68b5-4978-b6c0-f416cd2d30a2" />
<img width="1600" height="843" alt="image" src="https://github.com/user-attachments/assets/76d2f55c-ee45-4b88-905a-44413e2e23d0" />

### **Important Failure Points**

| Topology | What can cause network failure?      |
| -------- | ------------------------------------ |
| Star     | Failure of the central switch or hub |
| Bus      | Break in the backbone cable          |
| Ring     | Broken cable or device               |

----------------------
# **Task 2: A Primer on Subnetting**

## **1. What is Subnetting?**
<img width="1022" height="843" alt="image" src="https://github.com/user-attachments/assets/d37ae947-d96b-43d4-b8a0-9dced13e7c9f" />

**Subnetting** is the process of dividing one large network into smaller networks called **subnets**.

Think of it like dividing a cake into smaller slices so that each person gets a separate portion.

**Example: Business Departments**

A business may have different departments:

- Accounting
- Finance
- Human Resources

Subnetting allows network administrators to assign separate network sections to different departments so that information reaches the correct network.

## **2. Subnet Mask**

A **subnet mask** is used to divide an IP address into network and host portions. It helps identify which part of an IP address represents the network and which part represents a device.

- An IP address contains 4 octets.
- A subnet mask also contains 4 octets (32 bits).
- Each octet has a value ranging from 0 to 255.

Example:

```plaintext
IP Address:  192.168.1.100
Subnet Mask: 255.255.255.0
```
<img width="682" height="247" alt="image" src="https://github.com/user-attachments/assets/c180b0c5-f9b2-42aa-956a-10a267c272bf" />

## **3. Three Important IP Address Types**

Subnets use IP addresses for three main purposes:
<img width="1532" height="397" alt="image" src="https://github.com/user-attachments/assets/3a0dad5e-7318-4d6a-9f90-2b04e5c41f8c" />


### **A. Network Address**

- Identifies a particular network.
- Represents the starting address of that network.

Example: `192.168.1.0`

A device with IP `192.168.1.100` belongs to the network `192.168.1.0/24`.

### **B. Host Address**

- Identifies an individual device within a network.
- Each device connected to the subnet has its own host IP address.

Example: `192.168.1.100`

### **C. Default Gateway**

- A special address assigned to a device, usually a router, that forwards data to other networks.
- When a device needs to communicate outside its own subnet, it sends the data to the default gateway.
- Usually uses the first or last available host address, such as `.1` or `.254` in a typical `/24` network.

Example: `192.168.1.254`

## **4. Why Do We Need Subnetting?**

Small home networks usually operate on one subnet because they rarely need more than 254 usable device addresses.

Larger organisations have many connected devices, such as:

- Computers
- Printers
- Security cameras
- Sensors

Subnetting helps divide these devices into manageable network sections.

## **5. Benefits of Subnetting**

| Benefit          | Explanation                                                                            |
| ---------------- | -------------------------------------------------------------------------------------- |
| **Efficiency**   | Organises network devices into smaller sections.                                       |
| **Security**     | Separates different groups of devices and helps control communication between them.    |
| **Full Control** | Allows administrators to manage and assign network sections according to requirements. |

## **6. Real-World Example: Café Network**

A café can have two separate networks:

1. **Private Network:** Used by employees, cash registers and other business devices.
2. **Public Network:** Used by customers through the café's Wi-Fi hotspot.

Subnetting allows these two networks to remain separated while still having access to larger networks such as the Internet.

This improves network organisation and helps protect the café's internal devices from public network users.

<img width="1591" height="835" alt="image" src="https://github.com/user-attachments/assets/61f904f5-8463-459b-9c8f-ef80819539c6" />
------------------
# **Task 3: ARP (Address Resolution Protocol)**

## **1. What is ARP?**

**ARP (Address Resolution Protocol)** is a protocol used by devices in a network to find the **MAC address associated with a given IP address**.

Remember that network devices have two important identifiers:

- **IP Address:** Identifies a device logically on a network.
- **MAC Address:** Identifies a device at the physical (hardware) level.

**Why do we need ARP?**

When one device wants to communicate with another device on the same local network, it needs the destination device's MAC address to send the data.

ARP helps find that MAC address using the known IP address.

## **2. How Does ARP Work?**

Each device maintains a record of IP-to-MAC address mappings called an **ARP Cache**.

Think of an ARP cache as a contact list:

- IP address = Person's name.
- MAC address = Person's contact number.
- ARP cache = Saved contact list.

It stores mappings so the device doesn't have to search for the same MAC address repeatedly.

## **3. Two Types of ARP Messages**

ARP uses two main messages to discover and identify devices.

### **A. ARP Request**

- The requesting device broadcasts a message to all devices on the local network.
- It asks: **"Which device has this IP address? Tell me your MAC address."**
- All devices receive the request, but only the device with the matching IP address should respond.

### **B. ARP Reply**

- The device that owns the requested IP address responds.
- It sends its MAC address to the requesting device.
- The requesting device saves the IP-to-MAC mapping in its ARP cache.

## **4. ARP Working Process**
<img width="671" height="676" alt="image" src="https://github.com/user-attachments/assets/46b1985a-a929-48f3-a0f3-c1e3fd0236c7" />

Suppose Computer A wants to communicate with Computer B.

1. Computer A knows Computer B's IP address but doesn't know its MAC address.
2. Computer A checks its ARP cache for an existing mapping.
3. If the mapping is unavailable, Computer A sends an **ARP Request** as a broadcast to the local network.
4. All devices receive the request.
5. The device whose IP matches the requested IP sends an **ARP Reply** containing its MAC address.
6. Computer A receives the reply.
7. Computer A stores the IP-to-MAC mapping in its ARP cache for future communication.

## **5. ARP Request vs ARP Reply**

| ARP Request                                     | ARP Reply                                   |
| ----------------------------------------------- | ------------------------------------------- |
| Sent by the requesting device.                  | Sent by the device owning the requested IP. |
| Broadcast message.                              | Normally a unicast response.                |
| Asks for the MAC address associated with an IP. | Provides the requested MAC address.         |
| Received by devices on the local network.       | Sent back to the requesting device.         |

<img width="1572" height="566" alt="image" src="https://github.com/user-attachments/assets/73d8ec7c-3216-46e1-a10b-103123e73dfc" />

**Simple formula:**

`Known IP Address → ARP Request → ARP Reply → MAC Address → ARP Cache`

-----
# **Task 4: DHCP (Dynamic Host Configuration Protocol)**

## **1. What is DHCP?**

**DHCP (Dynamic Host Configuration Protocol)** automatically assigns IP addresses to devices when they connect to a network.

Without DHCP, an IP address must be manually configured on each device.

A DHCP server can provide:

- IP address
- Subnet mask
- Default gateway
- DNS server address

**Example:** When your phone connects to Wi-Fi, DHCP automatically assigns it an IP address so it can communicate over the network.

### **2. DORA Method**

DORA is the four-step process used by DHCP to assign an IP address to a device.

[What is DHCP DORA Process](https://images.openai.com/static-rsc-4/A6IvIV-IHtaZekx_QQn6rVFu9zYLP7V_-hhG5Tw0rw0qy_lvHBsozA2v1smM0Vrl0FHdbhvPqxt7mykbaXWcyrpH60hq_oGetfMucuaLcMtW7W3yfqnWsG8xCb3NX-gvSmlAHh9OiGAqlnXvqGR-rRvQzb4SiyzgIEZeF6f4Rd0?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/what-dhcp-dora-process-mohammed-sami-wn1if?utm_source=chatgpt.com)

DORA stands for:

1\. **D – Discover**

- The device broadcasts a DHCP Discover message to find available DHCP servers.
- It is essentially asking: "Is there any DHCP server available?"

2\. **O – Offer**

- The DHCP server replies with a DHCP Offer.
- It offers an available IP address along with other network configuration details.
- It is saying: "You can use this IP address."

3\. **R – Request**

- The device sends a DHCP Request message to indicate that it wants to use the offered IP address.
- It is saying: "I accept this IP address."

4\. **A – Acknowledge (ACK)**

- The DHCP server sends a DHCP ACK message to confirm the assignment.
- The device can now start using the assigned IP address.

### **3. DORA Process Summary**
<img width="598" height="876" alt="image" src="https://github.com/user-attachments/assets/595a6160-4654-4841-8587-1fa901b931c5" />

| Step | Message       | Purpose                            |
| ---- | ------------- | ---------------------------------- |
| 1    | DHCP Discover | Device searches for a DHCP server. |
| 2    | DHCP Offer    | Server offers an IP address.       |
| 3    | DHCP Request  | Device requests the offered IP.    |
| 4    | DHCP ACK      | Server confirms the IP assignment. |


### **4. Important Point**

DHCP eliminates the need to manually configure IP addresses on every device. It makes network management easier and reduces the chances of IP address conflicts caused by incorrect manual configuration.
<img width="1587" height="447" alt="image" src="https://github.com/user-attachments/assets/42fa2298-3a56-479e-a948-615443ba1a7f" />

-----------------------
