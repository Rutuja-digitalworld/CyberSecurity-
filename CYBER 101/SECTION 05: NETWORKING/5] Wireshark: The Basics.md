# **🦈 Task 1 – Introduction**

## **📌 What is Wireshark?**

- **Wireshark** is an open-source and cross-platform network packet analyser.
- It is used to:
  - Capture and analyse live network traffic.
  - Inspect packet capture files (**PCAP**).
  - Investigate network communication.
- It is one of the commonly used tools for packet analysis.
- In this room, we will learn the basics of Wireshark and perform fundamental packet analysis.

## **🎯 Learning Objectives**

- Navigate and configure Wireshark.
- Inspect packets and discover information from different layers of **TCP/IP**.
- Apply display filters to analyse specific packets.

## **⚙️ Environment Setup**

- Start the **Lab Machine** using the Start Lab Machine button.
- The machine opens in **Split-Screen view**.
- If it is not visible, click the blue **Show Split View** button.
- Two packet capture files are provided inside the VM:

<img width="1225" height="232" alt="image" src="https://github.com/user-attachments/assets/af64b50b-5d6f-4a07-b681-667baedcfa1a" />

----------------------

# **🦈 Task 2 – Tool Overview**

## **🔍 Use Cases of Wireshark**

Wireshark is a powerful network traffic analyser used for:

- **Network Troubleshooting:** Detecting network problems such as network load failure points and congestion.
- **Security Analysis:** Detecting security anomalies such as rogue hosts, abnormal port usage and suspicious traffic.
- **Protocol Investigation:** Learning protocol details such as response codes and payload data.

**Important Note**

- Wireshark is **not an Intrusion Detection System (IDS)**.
- It only helps analysts inspect and investigate packets in detail.
- It does not modify packets; it only reads them.
- Detecting network problems and security anomalies depends on the analyst's knowledge and investigation skills.

## **🖥️ GUI and Data**

Wireshark opens with a single all-in-one graphical interface containing five main sections:

| Section                           | Description                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Toolbar**                       | Contains menus and shortcuts for filtering, sorting, summarising, exporting and merging packets. |
| **Display Filter Bar**            | Used to apply filters and search for specific packets.                                           |
| **Recent Files**                  | Displays recently opened files. Double-click to reopen a file.                                   |
| **Capture Filter and Interfaces** | Used to set capture filters and select network interfaces for sniffing.                          |
| **Status Bar**                    | Displays tool status, profile information and packet statistics.                                 |

<img width="947" height="440" alt="image" src="https://github.com/user-attachments/assets/aa11943b-9bba-44ae-aa1f-c3ea8f5160cc" />

**Network Interface:** A connection point between a computer and a network. Examples: `lo`, `eth0` and `ens33`.

-----------------------------------------
## **📂 Loading PCAP Files**

- Wireshark allows users to open and analyse PCAP files.
- A PCAP file contains captured network packets.
- You can load a PCAP file using:
  - **File → Open**
  - Drag and drop the file into Wireshark.
  - Double-click the PCAP file.
- After loading, Wireshark displays the filename, packet count and packet details.

### **📑 Three Packet Analysis Panes**

| Pane                     | Description                                                                                                                 |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **Packet List Pane**     | Displays a summary of each packet, including source, destination, protocol and packet information.                          |
| **Packet Details Panel** | Shows the detailed protocol breakdown of the selected packet.                                                               |
| **Packet Bytes Pane**    | Displays the packet in hexadecimal and decoded ASCII format. Highlights the corresponding field selected in Packet Details. |

<img width="1102" height="437" alt="image" src="https://github.com/user-attachments/assets/1c906cc7-befc-438e-a4ad-89339bb468eb" />

--------------------------------------------
## **🎨 Colouring Packets**

- Wireshark uses different colours to identify packets based on protocols and conditions.
- Packet colours help analysts quickly identify protocols and spot unusual traffic.
- Custom colouring rules can be created using display filters.

<img width="932" height="410" alt="image" src="https://github.com/user-attachments/assets/e5e96f18-626c-49ad-9e3f-7ce44037f66e" />

### **Types of Packet Colouring**

1\. **Permanent Rules:**

- Saved in the Wireshark preferences/profile.
- Available in future program sessions.
- Created using the right-click menu or **View → Coloring Rules**.

2\. **Temporary Rules:**

- Available only during the current program session.
- Created using the right-click menu or **View → Conversation Filter**.
- Covered in Task 5.

\- **Colourise Packet List:** Activates or deactivates packet colouring rules.

-------------------------------
## **🦈 Traffic Sniffing**

<img width="943" height="436" alt="image" src="https://github.com/user-attachments/assets/f1a2930a-17ba-406d-8e73-f8191d8eb488" />

Traffic sniffing means capturing network traffic.

Wireshark provides three main buttons:


<img width="33" height="36" alt="image" src="https://github.com/user-attachments/assets/d614f640-ea29-4db3-95f7-247fe9e20160" />


Blue

  **Shark Button:** Starts packet capturing.

------------------
<img width="87" height="125" alt="image" src="https://github.com/user-attachments/assets/2eed8544-761c-4347-a040-4601ef4995cd" />


  Red

  **Stop Button:** Stops packet capturing.

-------------------------

<img width="132" height="120" alt="image" src="https://github.com/user-attachments/assets/5ccb6952-ea41-499c-9c6a-793ea3e4914e" />


  Green

  **Restart Button:** Restarts the capturing process.

------------------------
<img width="1701" height="45" alt="image" src="https://github.com/user-attachments/assets/6f5f1510-a7b2-41f3-9fd7-746b6bc2fb56" />

\- The status bar displays the selected sniffing interface and the number of collected packets.

## **🔗 Merge PCAP Files**

- Wireshark can combine two PCAP files into a single file.
- Use **File → Merge** to merge another PCAP file with the currently opened file.
- After selecting the second file, Wireshark displays its total packet count.
- Click **Open** to merge both files.
- Save the merged PCAP file before working on it.

<img width="1292" height="880" alt="image" src="https://github.com/user-attachments/assets/75ff0012-2357-458e-ad79-167d84e6ea04" />

-----------------------------------------
## **📋 View File Details**

File details help identify, classify and prioritise PCAP files, especially when working with multiple captures.

The file details include:

- File hash
- Capture time
- Capture file comments
- Network interface
- Capture statistics

<img width="1323" height="910" alt="image" src="https://github.com/user-attachments/assets/c6c78fb7-d2ea-45b7-a904-286ba8b8e2db" />

**To view file details:**

- Go to **Statistics → Capture File Properties**.
- Alternatively, click the PCAP icon at the bottom-left corner of Wireshark.

---------------------

# HANDS ON PRACTICAL CHALLENGE

# 1
You need to open the **Capture File Properties** of `Exercise.pcapng` and read its comments. Follow these steps:

## **Step 1: Open Wireshark**

1. Start your TryHackMe Lab Machine.
2. Open Wireshark.
3. Click **File → Open**.

<img width="920" height="828" alt="Screenshot 2026-12-31 170755" src="https://github.com/user-attachments/assets/a9bf02d0-cdaa-472b-ad1a-3a72cc430c1c" />

## **Step 2: Load Exercise.pcapng**

1. Navigate to the folder containing `Exercise.pcapng`.
2. Select `Exercise.pcapng`.
3. Click **Open**.

<img width="847" height="616" alt="Screenshot 2026-12-31 170803" src="https://github.com/user-attachments/assets/14f1edf5-d879-4a75-ab9d-08e504f456f1" />

<img width="807" height="470" alt="Screenshot 2026-12-31 170813" src="https://github.com/user-attachments/assets/e6946c6d-9754-4434-8a3a-4b53438c45eb" />

-----------------------------

## **Step 3: Open Capture File Properties**

There are two ways to do this:

**Method 1 (Menu):**

1. Click **Statistics** in the top menu.
2. Select **Capture File Properties**.

**Method 2 (Shortcut through GUI):**

1. Look at the bottom-left corner of Wireshark.
2. Find the small PCAP/file information icon.
3. Click it to open Capture File Properties.

<img width="830" height="623" alt="Screenshot 2026-12-31 170823" src="https://github.com/user-attachments/assets/77eb017a-37af-4795-a3f9-fcec6b219d42" />

## **Step 4: Read Capture File Comments**

1. A **Capture File Properties** window will appear.
2. Find the section named **Capture file comments**.
3. Read the text written inside it.
4. Look for the flag in the format `THM{...}`.

Answer location

**Statistics → Capture File Properties → Capture File Comments**

<img width="922" height="797" alt="Screenshot 2026-12-31 170858" src="https://github.com/user-attachments/assets/f49ed09a-9eff-417b-91c9-5e7970e4eff9" />

Enter the flag in the TryHackMe answer box.

<img width="1270" height="171" alt="image" src="https://github.com/user-attachments/assets/0482ad35-3ca0-40ae-941d-f4beda8861d0" />

------------------------------
# 2
To find the **total number of packets** in `Exercise.pcapng`:

1. Open `Exercise.pcapng` in Wireshark.
2. Look at the **bottom status bar** of Wireshark.
3. Find the packet count displayed there (e.g., `Packets: XXXX`).

Alternatively:

1. Go to **Statistics → Capture File Properties**.
2. Look for **Number of packets**.
3. Read the total.

<img width="912" height="303" alt="Screenshot 2026-12-31 171010" src="https://github.com/user-attachments/assets/b1682787-119e-4d8f-8ee4-017d25202fa2" />

Enter that number in TryHackMe.

<img width="1287" height="110" alt="image" src="https://github.com/user-attachments/assets/6e089f8b-cf5e-457c-b00a-503c0911d639" />

---------------------------
# 3
<img width="390" height="40" alt="image" src="https://github.com/user-attachments/assets/c1112c84-808e-4b16-87ee-ed1a9375de59" />

<img width="917" height="797" alt="Screenshot 2026-12-31 171027" src="https://github.com/user-attachments/assets/b4a24d1d-946f-4682-8b0d-7aeebfe2e6cd" />

---------------------------

# **🦈 Task 3 – Packet Dissection**

## **🔍 What is Packet Dissection?**

- Packet dissection is also known as **Protocol Dissection**.
- It involves investigating packet details by decoding available protocols and fields.
- Wireshark supports many protocols for packet dissection.
- You can also write your own dissection scripts.

<img width="1218" height="656" alt="image" src="https://github.com/user-attachments/assets/bb2a6e2e-e330-4f45-a53e-3b73ace65e2b" />

## **📚 Packet Details**

- Click on a packet in the **Packet List Pane** to view its details.
- Double-clicking a packet opens its details in a new window.
- Packets contain **5 to 7 layers**, depending on the protocols and available information.
- Wireshark uses the OSI model to break down packets for analysis.
- When you click any packet detail, the corresponding part gets highlighted in the **Packet Bytes Pane**.

<img width="1240" height="600" alt="image" src="https://github.com/user-attachments/assets/bb7c0509-c9e1-4a36-9eb1-40b18310d159" />

-----------------------------
## **📦 Seven Layers of Packet Details**

Wireshark displays packet information in seven sections:

### **1. Frame (Layer 1) 📋**

- Shows which frame or packet is being analysed.
- Contains details related to the **Physical Layer** of the OSI model.

<img width="822" height="425" alt="image" src="https://github.com/user-attachments/assets/6909b109-c40c-4041-a615-e132f7b67853" />

------------------------------
### **2. Source [MAC] (Layer 2) 💻**

- Displays source and destination **MAC addresses**.
- Belongs to the **Data Link Layer**.

<img width="1115" height="117" alt="image" src="https://github.com/user-attachments/assets/0d60e028-8ae5-443b-8581-a3eb5dc36a41" />

-------------------------------------------
### **3. Source [IP] (Layer 3) 🌐**

- Displays source and destination **IPv4 addresses**.
- Belongs to the **Network Layer**.

<img width="825" height="335" alt="image" src="https://github.com/user-attachments/assets/2450684d-ca13-462f-916b-82fba4d25b55" />

-----------------------------------------------
### **4. Protocol (Layer 4) 🔗**

- Displays details of the transport protocol used, such as **TCP or UDP**.
- Shows source and destination port numbers.
- Belongs to the **Transport Layer**.

<img width="1038" height="530" alt="image" src="https://github.com/user-attachments/assets/dea2a279-4a8e-4dc5-aaf5-5cda315def97" />

-----------------------------------------------
### **5. Protocol Errors ⚠️**

- An extension of Layer 4.
- Shows specific TCP segments that need to be reassembled.

<img width="1222" height="147" alt="image" src="https://github.com/user-attachments/assets/df36fc33-fbef-4a05-90d7-1dd0eab78b51" />

-----------------------------------------
### **6. Application Protocol (Layer 5) 📡**

- Displays details of application protocols such as:
  - HTTP
  - FTP
  - SMB
- Belongs to the **Application Layer**.

<img width="1222" height="351" alt="image" src="https://github.com/user-attachments/assets/60a4e6ff-81ba-4640-baf5-71b749d748b0" />

-------------------------------------------
### **7. Application Data 📄**

- An extension of Layer 5.
- Displays application-specific data carried by the packet.

<img width="1181" height="98" alt="image" src="https://github.com/user-attachments/assets/103aa633-5fdb-4120-9e29-68f50861a23d" />

------------------------------------------
# HANDS ON PRACTICAL
Follow these steps in Wireshark one by one. Use `Exercise.pcapng`, not `http1.pcapng`.

## **1. Which markup language is used under the HTTP protocol?**

Answer: 

<img width="1277" height="98" alt="image" src="https://github.com/user-attachments/assets/6367a2fc-87c1-409f-b655-b4a3421e931b" />


1. Open `Exercise.pcapng` in Wireshark.
2. Find packet number **38** in the Packet List Pane.
3. Click packet 38.
4. Go to the **Packet Details Panel**.
5. Find and expand **Hypertext Transfer Protocol**.
6. Inspect the HTTP details to identify the markup language.
7. The answer is **eXtensible Markup Language**.

<img width="837" height="722" alt="Screenshot 2026-12-31 172058" src="https://github.com/user-attachments/assets/7846e551-c887-450d-b704-28537b35a511" />

-----------------------------

## **2. What is the arrival date of the packet?**

Answer: 

<img width="1276" height="102" alt="image" src="https://github.com/user-attachments/assets/d39ac16b-8d87-47a6-9dde-67ba590f5196" />


1. Select packet number **38**.
2. In the Packet Details Panel, expand **Frame**.
3. Find **Arrival Time**.
4. Check the date shown in the timestamp.
5. Convert it into the required format: `Month/Day/Year`.
6. Answer: **05/13/2004**.

<img width="1091" height="496" alt="Screenshot 2026-12-31 172201" src="https://github.com/user-attachments/assets/0c542cd2-9635-44fd-8bc5-7fff582ab997" />

--------------------------

## **3. What is the TTL value?**

Answer: 

<img width="1287" height="97" alt="image" src="https://github.com/user-attachments/assets/7c318c74-37e8-4950-aa66-3d167f10bb5c" />


1. Select packet number **38**.
2. Find **Internet Protocol Version 4 (IPv4)** in Packet Details.
3. Expand it.
4. Find **Time to Live (TTL)**.
5. Read the displayed value.
6. Answer: **47**.

<img width="830" height="295" alt="Screenshot 2026-12-31 172251" src="https://github.com/user-attachments/assets/2e02f9da-3b92-4ba9-af33-16f069d7d9a2" />

----------------------------------
## **4. What is the TCP payload size?**

Answer: 

<img width="1275" height="102" alt="image" src="https://github.com/user-attachments/assets/7b578a11-3889-406c-913c-295ff66d1af5" />


1. Select packet number **38**.
2. Find **Transmission Control Protocol (TCP)** in Packet Details.
3. Expand it.
4. Look for **TCP segment Len**.
5. This field shows the TCP payload length.
6. Answer: **424 bytes**.

<img width="567" height="262" alt="Screenshot 2026-12-31 172352" src="https://github.com/user-attachments/assets/a28b4583-7c30-44d8-864b-57e992ed29f1" />


----------------------
## 5
<img width="1278" height="57" alt="image" src="https://github.com/user-attachments/assets/3903e200-fe25-4370-824e-e21f491fe6d8" />

### **Step 1: Easier method**

Display Filter Bar mein ye filter try karo:

```wireshark
http contains "ETag"
```

Press Enter.

<img width="1038" height="722" alt="Screenshot 2026-12-31 172928" src="https://github.com/user-attachments/assets/9eef6a0b-ea73-44cc-b3cf-27e358ba264d" />

<img width="1267" height="127" alt="image" src="https://github.com/user-attachments/assets/faad1d00-1f9b-4bd9-bf78-a2981a20a381" />

--------------------------------------

# **🦈 Task 4 – Packet Navigation**

## **🔢 Packet Numbers**

- Wireshark assigns a **unique number** to every captured packet.
- It helps analysts:
  - Count and identify packets.
  - Navigate large packet captures.
  - Return to a specific packet during investigation.
  - Track specific events easily.

## **🎯 Go to Packet**

- Packet numbers help navigate directly to a particular packet.
- Wireshark allows navigation between packets (up and down).
- It also supports:
  - In-frame packet tracking.
  - Finding the next packet in a particular part of a conversation.
- Use the **Go** menu or toolbar to navigate to a specific packet.

## **🔎 Find Packets**

- Wireshark can search packets using their **content**, not just packet numbers.
- Use **Edit → Find Packet** to search for specific information or events.
- Helpful for identifying intrusion patterns and network failure traces.

### **Types of Search Input**

Wireshark supports four search input types:

1. **Display Filter:** Searches using Wireshark display filter expressions.
2. **Hex:** Searches using hexadecimal values.
3. **String:** Searches for specific text.
4. **Regex:** Searches using regular expressions.

- String and Regex are commonly used.
- Searches are **case-insensitive by default**.
- Case sensitivity can be enabled using the radio button.

### **Search Fields**

You can search in three different panes:

- **Packet List Pane**
- **Packet Details Pane**
- **Packet Bytes Pane**

**Important:**

Choose the correct search field according to where the required information is available. For example, searching for Packet Details information in the Packet List Pane may not return results.

## **📌 Mark Packets**

- Marking helps analysts highlight specific packets for further investigation.
- It is useful for:
  - Identifying important or suspicious packets.
  - Pointing out events of interest.
  - Selecting packets for export.
- Packets can be marked or unmarked using the **Edit** menu or right-click menu.
- Marked packets appear **black**, regardless of their original colour.
- Marking information is temporary and is lost when the capture file is closed.

## **💬 Packet Comments**

- Comments can be added to specific packets.
- They help analysts:
  - Record important observations.
  - Highlight suspicious activities.
  - Share investigation notes with other analysts.
- Unlike packet marking, comments can remain saved inside the capture file until manually removed.

## **📤 Export Packets**

- A capture file may contain thousands of packets.
- Wireshark is not an IDS, so analysts may need to separate specific packets for deeper investigation.
- Exporting packets helps:
  - Share only suspicious or relevant packets.
  - Remove unnecessary information from the investigation.
  - Focus on a specific incident.
- Use the **File** menu to export packets.

## **📁 Export Objects (Files)**

- Wireshark can extract files transferred over a network.
- Security analysts can save shared files for further investigation.
- Export Objects is available only for selected protocols:

* DICOM
* HTTP
* IMF
* SMB
* TFTP

## **🕒 Time Display Format**

- Wireshark displays packets in the order they were captured.
- By default, time is displayed as **Seconds Since Beginning of Capture**.
- Analysts can change the time format for easier investigation.
- **UTC (Coordinated Universal Time)** is a commonly used time display format.
- To change the format, use **View → Time Display Format**.

## **🚨 Expert Info**

- Wireshark detects specific protocol states to help identify possible network problems and anomalies.
- Expert Info provides suggestions, not confirmed security incidents.
- It may produce **false positives** or **false negatives**.

### **Severity Levels**

| Severity  | Colour | Information                                                  |
| --------- | ------ | ------------------------------------------------------------ |
| **Chat**  | Blue   | Information about normal workflow.                           |
| **Note**  | Cyan   | Notable events, such as application error codes.             |
| **Warn**  | Yellow | Warnings, such as unusual error codes or problem statements. |
| **Error** | Red    | Problems such as malformed packets.                          |

### **Frequently Encountered Information Groups**

| Group          | Information                 |
| -------------- | --------------------------- |
| **Checksum**   | Checksum errors.            |
| **Deprecated** | Deprecated protocol usage.  |
| **Comment**    | Packet comment detection.   |
| **Malformed**  | Malformed packet detection. |

### **Where to Find Expert Info?**

You can access Expert Info in two ways:

1. Click the **lower-left section** of the Wireshark status bar.
2. Go to **Analyse → Expert Information**.

The Expert Information window displays:

- Packet number
- Summary
- Group
- Protocol
- Total occurrences

