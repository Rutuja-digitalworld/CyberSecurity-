# **Task 1: What are Packets and Frames?**

### **1. What are Packets and Frames?**

**Packets and Frames** are small pieces of data used to transfer information across a network. Multiple pieces of data are combined at the destination to reconstruct the original message.

Although both carry data, they belong to different layers of the OSI model.

- **Packet:** A unit of data at Layer 3 (Network Layer).
- **Frame:** A unit of data at Layer 2 (Data Link Layer).

### **2. Difference Between Packets and Frames**

| Feature    | Packet                       | Frame                                           |
| ---------- | ---------------------------- | ----------------------------------------------- |
| OSI Layer  | Layer 3 – Network            | Layer 2 – Data Link                             |
| Contains   | IP header and payload        | Encapsulated packet with additional information |
| Addressing | IP addresses                 | MAC addresses                                   |
| Purpose    | Carries data across networks | Carries packets over a local network            |
| Data Unit  | Packet                       | Frame                                           |

### **3. Encapsulation Process**

**Encapsulation** is the process of adding additional information to data as it moves through the OSI layers.

- The Network Layer (Layer 3) creates a packet containing IP addressing information.
- The Data Link Layer (Layer 2) encapsulates the packet inside a frame.
- The frame adds additional information, such as MAC addresses.
- At the destination, the frame is opened and the packet is extracted.

**Example – Mailing a Letter:**

- **Letter:** Represents the packet containing the actual message.
- **Envelope:** Represents the frame carrying the letter.
- **Opening the envelope:** Represents removing the frame to access the packet.

### **4. Why are Packets Used?**

Packets make data communication more efficient because information is divided into smaller pieces instead of sending one large message at once.

- Reduces the chances of network bottlenecks.
- Allows data to travel in smaller pieces across a network.
- Helps reconstruct the original information at the destination.

**Example:** When loading an image from a website, the image is divided into smaller packets. These packets reach your computer and are reconstructed to display the complete image.

### **5. Important Packet Headers**

An IP packet contains headers that provide additional information required for network communication.

| Header                  | Description                                                                                                                              |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Time to Live (TTL)**  | Sets an expiry limit for a packet. It prevents packets from circulating endlessly in a network.                                          |
| **Checksum**            | Helps check data integrity. If data changes, the calculated checksum may differ from the expected value, indicating corruption.          |
| **Source Address**      | Contains the IP address of the device sending the packet. It helps identify where the packet came from and where replies should be sent. |
| **Destination Address** | Contains the IP address of the device to which the packet is being sent. It identifies the intended destination.                         |

<img width="1243" height="232" alt="image" src="https://github.com/user-attachments/assets/a8941002-10d9-4376-9786-e4a1ac8b6aab" />

-------------------

# **Task 2: TCP/IP (The Three-Way Handshake)**

### **1. What is TCP/IP?**

**TCP (Transmission Control Protocol)** is a communication protocol used to establish reliable connections between devices and ensure data is delivered correctly.

The **TCP/IP model** consists of four layers:

| Layer             | Description                                              |
| ----------------- | -------------------------------------------------------- |
| Application       | Provides network services to applications.               |
| Transport         | Handles communication between devices using TCP or UDP.  |
| Internet          | Handles IP addressing and routing of packets.            |
| Network Interface | Handles physical network communication and transmission. |

- TCP/IP is a simplified version of the OSI model.
- Data passes through each layer during communication.
- Each layer adds information to the data. This process is called **Encapsulation**.
- The reverse process is called **Decapsulation**.

### **2. What is TCP?**

**TCP (Transmission Control Protocol)** is a connection-based protocol that establishes a connection between a client and a server before transferring data.

- Establishes a connection before sending data.
- Guarantees reliable and accurate data delivery.
- Ensures data arrives in the correct order.
- Detects errors and retransmits missing data.
- Uses acknowledgements to confirm successful data reception.

### **3. Advantages and Disadvantages of TCP**

| Advantages of TCP                                                  | Disadvantages of TCP                                 |
| ------------------------------------------------------------------ | ---------------------------------------------------- |
| Guarantees data integrity.                                         | Requires a reliable connection between devices.      |
| Ensures data is received in the correct order.                     | Missing data must be retransmitted.                  |
| Synchronises devices to prevent them from being flooded with data. | Can cause delays when connections are slow.          |
| Performs additional processes to ensure reliability.               | Slower than UDP because it performs more operations. |

### **4. Important TCP Headers**

TCP packets contain different sections of information called **Headers**. These headers help devices manage communication and data transmission.

| Header                     | Description                                                                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Source Port**            | Port number used by the sending device to identify the application sending data. It is generally selected dynamically from available ports. |
| **Destination Port**       | Port number of the application or service running on the receiving device. Example: HTTP uses port 80.                                      |
| **Source IP**              | IP address of the device sending the packet.                                                                                                |
| **Destination IP**         | IP address of the device receiving the packet.                                                                                              |
| **Sequence Number**        | Identifies the position of data in the transmission so that it can be reconstructed in the correct order.                                   |
| **Acknowledgement Number** | Indicates the next sequence number expected by the receiving device.                                                                        |
| **Checksum**               | Used to detect errors or corruption in transmitted data.                                                                                    |
| **Data**                   | Contains the actual information being transmitted, such as file contents.                                                                   |
| **Flag**                   | Controls how a TCP packet should be handled, including connection establishment and termination.                                            |

### **5. What is the Three-Way Handshake?**

The **TCP Three-Way Handshake** is the process used to establish a reliable connection between a client and a server before data transmission begins.

It consists of three steps:
<img width="613" height="590" alt="image" src="https://github.com/user-attachments/assets/0734a178-e79d-4b4b-97a7-fcade2103e6a" />

**1. SYN (Synchronize)**

- The client sends a SYN packet to the server.
- It requests a connection and provides its Initial Sequence Number (ISN).
- Example: Client sends ISN = 0.

**2. SYN/ACK (Synchronize/Acknowledge)**

- The server responds with a SYN/ACK packet.
- It acknowledges the client's sequence number.
- It also sends its own Initial Sequence Number.
- Example: Server sends ISN = 5000 and acknowledges the client's sequence number 0.

**3. ACK (Acknowledge)**

- The client sends an ACK packet to the server.
- It acknowledges the server's sequence number.
- Both devices have now synchronised their sequence numbers.
- The TCP connection is established, and data transmission can begin.

### **6. Three-Way Handshake Summary**

| Step | Message | Description                                                                  |
| ---- | ------- | ---------------------------------------------------------------------------- |
| 1    | SYN     | Client requests a connection and sends its initial sequence number.          |
| 2    | SYN/ACK | Server acknowledges the client's request and sends its own sequence number.  |
| 3    | ACK     | Client acknowledges the server's sequence number. Connection is established. |

### **7. TCP Sequence Numbers**

Sequence numbers help TCP arrange received data in the correct order.

- Each device generates an Initial Sequence Number (ISN).
- Both devices exchange and acknowledge their sequence numbers during the handshake.
- TCP uses sequence numbers to track transmitted data.
- The acknowledgement number indicates the next sequence number expected.

**Example from the task:**

| Device          | Initial Sequence Number | Next Sequence Number |
| --------------- | ----------------------- | -------------------- |
| Client (Sender) | 0                       | 1                    |
| Client (Sender) | 1                       | 2                    |
| Client (Sender) | 2                       | 3                    |

This helps the receiving device identify the correct order of transmitted data.

### **8. Important TCP Flags / Messages**

TCP uses different flags to control connection establishment, data transmission and connection termination.

| Flag        | Full Form / Meaning     | Purpose                                                                     |
| ----------- | ----------------------- | --------------------------------------------------------------------------- |
| **SYN**     | Synchronize             | Initiates a connection and synchronises sequence numbers.                   |
| **SYN/ACK** | Synchronize/Acknowledge | Acknowledges the connection request and sends the server's sequence number. |
| **ACK**     | Acknowledgement         | Confirms successful receipt of data or handshake messages.                  |
| **DATA**    | Data                    | Represents the actual data transmitted after connection establishment.      |
| **FIN**     | Finish                  | Used to close a TCP connection properly.                                    |
| **RST**     | Reset                   | Abruptly terminates a TCP connection when an error or problem occurs.       |

### **9. TCP Closing a Connection**

TCP connections must be closed properly after data transmission is completed because they consume system resources.

The connection termination process uses the **FIN and ACK flags**.

<img width="600" height="607" alt="image" src="https://github.com/user-attachments/assets/40bd2c4a-27f2-4df8-8cf9-87eb2fedd663" />

**Steps involved:**

1. **FIN:** Alice sends a FIN packet to Bob, indicating that she wants to close the connection.
2. **ACK:** Bob acknowledges that he received Alice's FIN packet.
3. **FIN:** Bob sends his own FIN packet to indicate that he also wants to close the connection.
4. **ACK:** Alice acknowledges Bob's FIN packet, completing the connection termination process.

<img width="1237" height="248" alt="image" src="https://github.com/user-attachments/assets/749dcaf8-6d40-4950-9049-2e3533beb2da" />

-------------

# TASK 3: PRACTICAL HANDSHAKE 
<img width="913" height="508" alt="Screenshot 2026-12-25 000834" src="https://github.com/user-attachments/assets/1dd7f953-83c1-4f90-9f05-1c512cac1d79" />
<img width="841" height="472" alt="Screenshot 2026-12-25 000858" src="https://github.com/user-attachments/assets/a499f585-82ec-4d1b-9280-898ca9ff9106" />
<img width="877" height="505" alt="Screenshot 2026-12-25 000913" src="https://github.com/user-attachments/assets/87617902-8bf4-4f76-a987-18fcd83f91e8" />
<img width="902" height="637" alt="Screenshot 2026-12-25 000931" src="https://github.com/user-attachments/assets/ecc1a3c0-8d55-4e12-b57e-ae09a2713c54" />
