# **Task 1: What is the OSI Model?**

### **1. What is the OSI Model?**

**OSI (Open Systems Interconnection) Model** is a networking model that provides a standard framework for how networked devices send, receive and interpret data.

- It consists of **7 layers**.
- Each layer has a specific responsibility in network communication.
- It allows devices with different functions and designs to communicate with each other.
- The process of adding information to data as it travels through the layers is called **Encapsulation**.

### **2. Seven Layers of the OSI Model**

The OSI model consists of seven layers, arranged from Layer 7 to Layer 1.
<img width="730" height="540" alt="image" src="https://github.com/user-attachments/assets/ab859db6-b6f3-4ec7-8615-8e25b9a069b1" />


### **3. OSI Layer Sequence**

Data travels through the OSI layers in opposite directions depending on whether it is being sent or received.

**1. Sender → Receiver (Encapsulation)**

- Data moves from the top layer to the bottom layer.
- Sequence: **Layer 7 → Layer 1**.

`Application → Presentation → Session → Transport → Network → Data Link → Physical`

**2. Receiver → Sender (Decapsulation)**

- Data moves from the bottom layer to the top layer.
- Sequence: **Layer 1 → Layer 7**.

`Physical → Data Link → Network → Transport → Session → Presentation → Application`

### **5. Important Points**

- **Encapsulation:** Adding information to data as it moves down the OSI layers at the sender.
- **Decapsulation:** Processing and removing the added information as data moves up the OSI layers at the receiver.
- The OSI model ensures standardized communication between different network devices.
<img width="1572" height="435" alt="image" src="https://github.com/user-attachments/assets/152dc444-1bd3-43c8-92c2-c973fe7eac84" />

----------------

# **Task 2: Layer 1 – Physical**

### **1. What is the Physical Layer?**
<img width="761" height="415" alt="image" src="https://github.com/user-attachments/assets/0c0c5322-903f-4c6f-9408-aca57c5dc93d" />

The **Physical Layer (Layer 1)** is the lowest layer of the OSI model. It deals with the physical hardware components used in network communication.

- It is responsible for transmitting raw data in the form of **bits (0s and 1s)**.
- Data is transferred between devices using electrical signals.
- It defines how bits are physically transmitted through a communication medium.

### **2. Examples of Physical Layer Components**

- Ethernet cables
- Network cables
- Connectors
- Hubs
- Physical network ports

**Example:** When two computers are connected using an Ethernet cable, the Physical Layer handles the transmission of electrical signals carrying binary data between them.
<img width="1572" height="437" alt="image" src="https://github.com/user-attachments/assets/f83e2008-5b11-4f6e-aa7f-55e43d226bb3" />

------------------------------

# **Task 3: Layer 2 – Data Link**

### **1. What is the Data Link Layer?**

The **Data Link Layer (Layer 2)** is responsible for physical addressing and transferring data between devices on the same local network.

- It receives a packet from the Network Layer (Layer 3).
- It adds the **MAC (Media Access Control) address** of the receiving device.
- It prepares data in a suitable format for transmission.
- The data unit at this layer is called a **Frame**.

### **2. What is a MAC Address?**

A **MAC (Media Access Control) Address** is a unique physical address used to identify a network interface on a network.

- Every network-enabled computer has a **NIC (Network Interface Card)**.
- Each NIC comes with a MAC address.
- MAC addresses are assigned by the manufacturer and stored in the network interface.
- They generally cannot be changed permanently, but they can be **spoofed** (temporarily made to appear as a different address).

**Example:** When data is sent to another device on the same local network, its MAC address helps identify the intended receiving device.

### **3. What is a NIC?**

**NIC (Network Interface Card)** is a hardware component that allows a device to connect to a network.

- It provides a network connection.
- It has a MAC address used for physical identification.
- It can be built into the motherboard or added separately.

<img width="1568" height="292" alt="image" src="https://github.com/user-attachments/assets/fa8c6396-abde-425f-a846-840534811c2d" />

-------------------------------

## **Task 4: Layer 3 – Network**

### **1. What is the Network Layer?**

The **Network Layer (Layer 3)** is responsible for routing data between different networks using IP addresses.

- It determines the most suitable path for data packets to reach their destination.
- It handles the routing and forwarding of packets.
- It also handles the reassembly of data from smaller chunks into a larger piece at the destination.
- It uses **IP (Internet Protocol) addresses** for logical addressing.

### **2. What is Routing?**
<img width="1277" height="635" alt="image" src="https://github.com/user-attachments/assets/bf3e3093-6c24-44fb-849a-f282b34725c9" />

**Routing** is the process of determining the most suitable path for data packets to travel from the source device to the destination device.

The best route is selected based on factors such as:

- **Shortest Path:** The path with the least number of devices (hops) that packets need to travel through.
- **Reliability:** The path that is less likely to lose packets.
- **Speed:** The path with a faster physical connection, such as fibre compared to copper.

### **3. Routing Protocols**

Routing protocols help routers determine the best path for forwarding packets.
| Protocol | Full Form                    | What is it?                                                                                                                                         | What is it used for?                                                                                                          |
| -------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **OSPF** | Open Shortest Path First     | A **link-state routing protocol** that allows routers to share network information and calculate the shortest/best available path to a destination. | Used in medium to large networks to find efficient routes based on factors such as link cost, bandwidth and network topology. |
| **RIP**  | Routing Information Protocol | A **distance-vector routing protocol** that determines routes based on the number of routers (hops) a packet must pass through.                     | Used in small or simple networks to select routes. It chooses the route with the fewest hops, with a maximum of 15 hops.      |
### **4. What are Layer 3 Devices?**

Devices that can route and forward packets using IP addresses are known as **Layer 3 devices**.

**Example:** A router connects different networks and forwards packets towards their destination using IP addresses.

**Remember:** Network Layer = IP Address + Routing + Packets + Routers.
<img width="1562" height="686" alt="image" src="https://github.com/user-attachments/assets/dc6c58c5-3abe-4a09-8a7a-d0d31064e797" />

-----------------------

## **Task 5: Layer 4 – Transport**

### **1. What is the Transport Layer?**

The **Transport Layer (Layer 4)** is responsible for transmitting data between devices across a network.

It mainly uses two protocols:

- **TCP (Transmission Control Protocol)**
- **UDP (User Datagram Protocol)**

These protocols determine how data is delivered from one device to another.

### **2. TCP (Transmission Control Protocol)**

**TCP** is a connection-oriented protocol designed to provide reliable and accurate data transmission.

- Establishes a connection between two devices before transmitting data.
- Ensures that data reaches the destination correctly.
- Uses error checking to detect missing or corrupted data.
- Ensures data is received and reassembled in the correct order.
- Retransmits missing data.
- Controls the transmission speed to prevent the receiving device from being overwhelmed.

**Advantages and Disadvantages of TCP**

| Advantages                                                       | Disadvantages                                                              |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Guarantees reliable and accurate data delivery.                  | Slower than UDP because it performs additional checks.                     |
| Ensures data is received in the correct order.                   | Requires a connection between devices.                                     |
| Detects missing data and retransmits it.                         | Retransmission can increase delay.                                         |
| Controls data transmission to prevent overwhelming the receiver. | Can be less suitable for real-time communication where speed is important. |

**Uses of TCP:**

- File sharing and downloads.
- Web browsing (HTTP/HTTPS).
- Sending emails.

**Example:** When downloading a PDF file, all parts must arrive correctly. TCP ensures that missing parts are retransmitted and the file is reconstructed properly.

In the diagram below, we can see how a picture of a cat is broken down into small pieces of data (known as packets) from the "webserver", where the "computer" re-constructs the picture of the cat into the correct order.

<img width="1177" height="407" alt="image" src="https://github.com/user-attachments/assets/7895bf67-e003-413c-9307-90b039037e3b" />

### **3. UDP (User Datagram Protocol)**

**UDP** is a connectionless protocol designed for faster data transmission without guaranteeing delivery.

- Does not establish a connection before sending data.
- Does not guarantee that data will reach the destination.
- Does not guarantee that data will arrive in the correct order.
- Does not retransmit lost data automatically.
- Has less overhead and is faster than TCP.

**Advantages and Disadvantages of UDP**

| Advantages                                                                    | Disadvantages                                         |
| ----------------------------------------------------------------------------- | ----------------------------------------------------- |
| Faster than TCP because it performs fewer checks.                             | Does not guarantee data delivery.                     |
| Does not require a continuous connection.                                     | Does not guarantee data arrives in the correct order. |
| Suitable for real-time communication.                                         | Lost packets are not automatically retransmitted.     |
| Allows applications to manage their own transmission and recovery mechanisms. | Unstable connections can result in missing data.      |

**Uses of UDP:**

- Video streaming.
- Online gaming.
- Voice and video calls.
- DNS queries.
- DHCP communication.

**Example:** During a video call, if a small piece of data is lost, the video may briefly become pixelated. UDP prioritizes continuous transmission instead of waiting for missing data.

Using the same example as before, we can now see that only Packets #1 and #3 have been received by the "Computer", meaning that half of the image is missing.

<img width="1116" height="390" alt="image" src="https://github.com/user-attachments/assets/936b44eb-f8d4-4973-82d2-5b3152061330" />

### **4. Difference Between TCP and UDP**

| Feature        | TCP                                | UDP                                  |
| -------------- | ---------------------------------- | ------------------------------------ |
| Full Form      | Transmission Control Protocol      | User Datagram Protocol               |
| Connection     | Connection-oriented                | Connectionless                       |
| Speed          | Slower                             | Faster                               |
| Reliability    | Reliable                           | No delivery guarantee                |
| Error Checking | Yes                                | Basic error detection using checksum |
| Data Order     | Maintains correct order            | No order guarantee                   |
| Retransmission | Retransmits lost data              | No automatic retransmission          |
| Usage          | File sharing, web browsing, emails | Streaming, gaming, voice/video calls |

<img width="1257" height="896" alt="image" src="https://github.com/user-attachments/assets/614002c4-77d3-4155-a6f0-a2fa801173bc" />

