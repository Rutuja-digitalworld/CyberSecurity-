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
