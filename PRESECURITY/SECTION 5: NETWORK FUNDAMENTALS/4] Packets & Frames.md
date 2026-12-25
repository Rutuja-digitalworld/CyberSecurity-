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


