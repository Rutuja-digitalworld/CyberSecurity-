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

# **Task 4: Layer 3 – Network**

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

# **Task 5: Layer 4 – Transport**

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

------------------

# **Task 6: Layer 5 – Session**

### **1. What is the Session Layer?**

The **Session Layer (Layer 5)** is responsible for creating, maintaining and terminating communication sessions between two devices.

- Once a connection is established, a session is created.
- It maintains the session while communication is active.
- It manages the communication between the sender and receiver.
- It closes the session when the connection is lost or remains inactive for a long time.

### **2. Functions of the Session Layer**

**1. Session Establishment**

- Creates a session between two communicating devices.
- Allows devices to start exchanging data.

**2. Session Maintenance**

- Maintains the session while communication is active.
- Ensures communication continues within the established session.

**3. Session Termination**

- Closes the session when communication is completed.
- Can terminate inactive sessions or sessions that have lost their connection.

**4. Checkpoints**

- A session can contain checkpoints to track the progress of data transmission.
- If data transmission is interrupted, communication can resume from the latest checkpoint instead of starting again from the beginning.
- This saves time and bandwidth.

<img width="1252" height="237" alt="image" src="https://github.com/user-attachments/assets/eb3ef5fd-56b8-4124-ad4d-fe54c2ea9c55" />

-----------------------------

# **Task 7: Layer 6 – Presentation**

### **1. What is the Presentation Layer?**

The **Presentation Layer (Layer 6)** is responsible for translating, formatting and standardising data so that different applications and devices can understand it.

- Acts as a translator between the Application Layer (Layer 7) and lower layers.
- Ensures data is presented in a common format, regardless of the software used.
- Allows applications developed differently to exchange and understand data.
- Handles data encryption and decryption.

### **2. Functions of the Presentation Layer**

**1. Data Translation**

- Converts data from one format into another so that the receiving device can understand it.
- Ensures compatibility between different applications.

**2. Data Formatting**

- Standardises the format of data during communication.
- Ensures information is displayed correctly on the receiving device.

**3. Encryption and Decryption**

- Encryption converts readable data into an unreadable format to protect it.
- Decryption converts encrypted data back into readable form.
- Helps maintain data confidentiality.

**4. Data Compression**

- Reduces the size of data before transmission.
- Helps save bandwidth and improve transmission efficiency.

### **3. Example**

When you send an email using one email application and the receiver opens it using another email application, the Presentation Layer helps ensure that the email content is interpreted and displayed correctly.

<img width="1258" height="240" alt="image" src="https://github.com/user-attachments/assets/e4db7466-f3d0-4ef6-9347-300cac46785d" />

------------------------------------------------

# **Task 8: Layer 7 – Application**

### **1. What is the Application Layer?**

The **Application Layer (Layer 7)** is the topmost layer of the OSI model. It provides protocols and rules that allow users and applications to interact with data sent or received over a network.

- It is the layer closest to the end user.
- It allows applications to communicate over a network.
- It provides a user-friendly interface through which users can access network services.
- It defines protocols and rules for data communication.

### **2. Examples of Application Layer Applications**

Everyday applications provide a **GUI (Graphical User Interface)** that allows users to interact with network services.

Examples include:

- **Email Clients:** Used to send and receive emails.
- **Web Browsers:** Used to access websites.
- **FileZilla:** Used to browse and transfer files between computers using FTP.

### **3. Application Layer Protocols**

| Protocol  | Full Form                          | What is it?                                                             | What is it used for?                                                       |
| --------- | ---------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **DNS**   | Domain Name System                 | A protocol/service that translates domain names into IP addresses.      | Used to find the IP address associated with a website name.                |
| **HTTP**  | Hypertext Transfer Protocol        | A protocol used for communication between web browsers and web servers. | Used to access and transfer web pages.                                     |
| **HTTPS** | Hypertext Transfer Protocol Secure | A secure version of HTTP that encrypts communication.                   | Used for secure website browsing.                                          |
| **FTP**   | File Transfer Protocol             | A protocol used to transfer files between computers over a network.     | Used to upload, download and browse files on a remote server.              |
| **SMTP**  | Simple Mail Transfer Protocol      | A protocol used to send emails.                                         | Used to send emails from clients to mail servers and between mail servers. |

### **4. Understanding the Given Screenshot**

<img width="1350" height="652" alt="image" src="https://github.com/user-attachments/assets/cc4c7c67-69b2-49fa-bc81-16a5d2925858" />

The screenshot shows a browser accessing an FTP server using the address `ftp://tbfc.net`.

- The browser displays folders such as Documents, Music, Family Photos and Scans.
- It also displays a file named `passwords.txt`.
- This demonstrates how users can interact with files stored on a remote server through an application.

**Remember:** Application Layer = User Interaction + Network Applications + Protocols.

<img width="1250" height="245" alt="image" src="https://github.com/user-attachments/assets/db79b60e-cc7c-4cc8-992a-410eab0b5ab2" />

--------------------

# Task 9: PRACTICAL OSI GAME 

Can you escape the OSI dungeon? Climb the levels in the correct order to escape the dungeon and reveal the flag
<img width="512" height="747" alt="image" src="https://github.com/user-attachments/assets/0c488a96-a882-4987-9a44-fedc28b6cac0" />
<img width="638" height="872" alt="Screenshot 2026-12-24 233624" src="https://github.com/user-attachments/assets/83b79597-7601-44ce-b311-d745b87bc6f6" />
<img width="643" height="843" alt="Screenshot 2026-12-24 233852" src="https://github.com/user-attachments/assets/1034f08b-1c57-41f8-bfbf-de7d3c541f46" />
