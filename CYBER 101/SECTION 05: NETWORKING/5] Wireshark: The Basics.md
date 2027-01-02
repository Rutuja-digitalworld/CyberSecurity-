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

<img width="1027" height="837" alt="image" src="https://github.com/user-attachments/assets/16e692ca-0d39-4cd1-92d7-04bcae9f25e4" />

--------------------------------
## **🎯 Go to Packet**

- Packet numbers help navigate directly to a particular packet.
- Wireshark allows navigation between packets (up and down).
- It also supports:
  - In-frame packet tracking.
  - Finding the next packet in a particular part of a conversation.
- Use the **Go** menu or toolbar to navigate to a specific packet.

<img width="992" height="455" alt="image" src="https://github.com/user-attachments/assets/707072b6-e329-488c-957f-6613d4739f4d" />

----------------------------------
## **🔎 Find Packets**

- Wireshark can search packets using their **content**, not just packet numbers.
- Use **Edit → Find Packet** to search for specific information or events.
- Helpful for identifying intrusion patterns and network failure traces.

<img width="953" height="443" alt="image" src="https://github.com/user-attachments/assets/f60e0951-386b-4e05-bb22-aab1b8aef744" />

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

<img width="943" height="416" alt="image" src="https://github.com/user-attachments/assets/ebd346bf-33ae-4df5-adb4-db93ba960713" />
<img width="932" height="251" alt="image" src="https://github.com/user-attachments/assets/28f7413f-2acb-4d7b-91e5-3a132ffd0b96" />

## **💬 Packet Comments**

- Comments can be added to specific packets.
- They help analysts:
  - Record important observations.
  - Highlight suspicious activities.
  - Share investigation notes with other analysts.
- Unlike packet marking, comments can remain saved inside the capture file until manually removed.
<img width="941" height="552" alt="image" src="https://github.com/user-attachments/assets/f115339b-6a79-4946-94e9-bad379e1ee65" />
<img width="250" height="203" alt="image" src="https://github.com/user-attachments/assets/9ad2c8b5-e0a3-4c95-87d9-6edae1e3eca4" />

## **📤 Export Packets**

- A capture file may contain thousands of packets.
- Wireshark is not an IDS, so analysts may need to separate specific packets for deeper investigation.
- Exporting packets helps:
  - Share only suspicious or relevant packets.
  - Remove unnecessary information from the investigation.
  - Focus on a specific incident.
- Use the **File** menu to export packets.

<img width="377" height="351" alt="image" src="https://github.com/user-attachments/assets/dbefb61c-8790-441d-9ff0-38f84911c29a" />
<img width="556" height="393" alt="image" src="https://github.com/user-attachments/assets/6a5b103b-53f9-4b38-bf68-7ceeb9a2bb70" />
<img width="207" height="113" alt="image" src="https://github.com/user-attachments/assets/b89b02a8-be7d-4a7d-acf3-faa7a9721d19" />

## **📁 Export Objects (Files)**

- Wireshark can extract files transferred over a network.
- Security analysts can save shared files for further investigation.
- Export Objects is available only for selected protocols:

* DICOM
* HTTP
* IMF
* SMB
* TFTP
<img width="950" height="416" alt="image" src="https://github.com/user-attachments/assets/d37ecaaa-721c-4f82-a245-456e7c8b1d9f" />
<img width="465" height="348" alt="image" src="https://github.com/user-attachments/assets/d43b5976-5471-474b-9a33-308309ee01d9" />
<img width="597" height="380" alt="image" src="https://github.com/user-attachments/assets/f267f0f7-29b6-4080-8a49-821c6ea1d2ab" />


## **🕒 Time Display Format**

- Wireshark displays packets in the order they were captured.
- By default, time is displayed as **Seconds Since Beginning of Capture**.
- Analysts can change the time format for easier investigation.
- **UTC (Coordinated Universal Time)** is a commonly used time display format.
- To change the format, use **View → Time Display Format**.

<img width="947" height="547" alt="image" src="https://github.com/user-attachments/assets/a3bfbd6b-617c-407c-8f15-7e6001c19dbc" />
<img width="1656" height="506" alt="image" src="https://github.com/user-attachments/assets/ecc8adff-8ed0-4cca-9669-6bc08e6a8550" />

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

<img width="1360" height="498" alt="image" src="https://github.com/user-attachments/assets/ed1358ad-8d5d-400b-9cf4-fc172a320aab" />

--------------------------------------------
# HANDS ON PRACTICAL CHALLENGE 
# 1
<img width="998" height="92" alt="image" src="https://github.com/user-attachments/assets/6b27a007-3dd2-4b91-bc02-efc82f71e5cf" />

Follow these steps to find **Artist 1** in `Exercise.pcapng`.

## **Step 1: Open the packet capture**

1. Open `Exercise.pcapng` in Wireshark.
<img width="920" height="828" alt="Screenshot 2026-12-31 170755" src="https://github.com/user-attachments/assets/6a596dbf-8453-4a07-90df-35208b8cca76" />

2. Make sure all packets are visible (clear any existing display filter).

<img width="847" height="616" alt="Screenshot 2026-12-31 170803" src="https://github.com/user-attachments/assets/b99f6522-c760-4ddb-b49a-00922c2a3e26" />
<img width="807" height="470" alt="Screenshot 2026-12-31 170813" src="https://github.com/user-attachments/assets/79343bc7-98f1-43a6-90bd-22721b81c844" />
<img width="830" height="623" alt="Screenshot 2026-12-31 170823" src="https://github.com/user-attachments/assets/0aa2aaec-08c3-4569-90d1-ae4b4a8235bf" />

## **Step 2: Search for&#x20;**`r4w`

1. Press **Ctrl + F**.
2. The **Find Packet** window will appear.
3. Configure the search options:

- **Find By:** String
- **Search In:** Packet details
- **Search:** `r4w`

4\. Click **Find**.

<img width="1915" height="727" alt="Screenshot 2026-12-31 180959" src="https://github.com/user-attachments/assets/2dd7a0c7-7e78-47bf-b4d5-db008a5ba634" />

## **Step 3: Identify Artist 1**

1. Wireshark will select the packet containing `r4w`.
2. Look at the middle **Packet Details Panel**.
3. Expand the relevant protocol section.
4. Look for the text containing `r4w`.
5. Read the information around it to identify **Artist 1**.

Look at the **bottom-left Packet Details / HTML content panel**, the highlighted line.

<img width="577" height="51" alt="image" src="https://github.com/user-attachments/assets/8f88b13e-db83-460a-a5bc-b7d3eea57826" />

Find this text:

```html
<a href="artists.php?artist=1">r4w8173</a>
```

- `artist=1` → Artist 1
- `r4w8173` → **Artist 1's name**

Answer: r4w8173

<img width="1420" height="120" alt="image" src="https://github.com/user-attachments/assets/cf15a861-dd14-452d-8dd7-9db7dea47bcc" />


--------------------------

# 2 
<img width="582" height="72" alt="image" src="https://github.com/user-attachments/assets/7572eb39-f564-42c2-a385-6c9e02bdddc6" />

Follow these steps to find the answer in Wireshark.

## **Step 1: Open Exercise.pcapng**

1. Open Wireshark.
2. Load `Exercise.pcapng`.
3. Clear any existing display filters.

## **Step 2: Go to Packet 12**

1. Press **Ctrl + G** (Go to Packet).
2. Enter `12`.
3. Click **Go**.

Wireshark will select packet number 12.

## **Step 3: Open Packet Comments**

1. Right-click **Packet 12** in the Packet List Pane.
2. Select **Packet Comment** from the menu.
3. A comment window will appear.

## **Step 4: Read the complete comment**

1. Read the comment carefully.
2. **Scroll all the way down to the end.**
3. Look for the answer mentioned at the bottom.

<img width="1917" height="573" alt="Screenshot 2026-12-31 181315" src="https://github.com/user-attachments/assets/7f632b39-53cc-4350-afbf-d946cdc4e9b1" />

<img width="422" height="265" alt="Screenshot 2026-12-31 181357" src="https://github.com/user-attachments/assets/75ad92c4-cb66-45b2-85d9-cf888e9b16db" />

Now the actual challenge is revealed! You need to extract a JPEG image from **Packet 39765** and calculate its MD5 hash.

Follow these steps carefully.

## **Step 5: Go to Packet 39765**

1. Close the comment window by clicking **OK**.
2. Press `Ctrl + G`.
3. Enter `39765`.
4. Click **Go**.

## **Step 2: Find the JPEG section**

1. Look at the middle **Packet Details Panel**.
2. Expand the relevant protocol sections.
3. Find the section named **JPEG**.
4. Right-click the JPEG section.

## **Step 3: Export the image**

1. Select **Export Packet Bytes** from the right-click menu.
<img width="1192" height="815" alt="Screenshot 2026-12-31 181552" src="https://github.com/user-attachments/assets/776663f4-847a-41b0-ba62-b72ec2e37b0e" />

2. A Save File window will appear.
3. Save the extracted file in your `Documents` folder.
<img width="958" height="757" alt="Screenshot 2026-12-31 181539" src="https://github.com/user-attachments/assets/2fec3655-aa30-4ca2-859c-bd55cb7e1ba1" />

4. Give it a name such as `extracted.jpg`.


## **Step 4: Calculate the MD5 hash**

1. Open the terminal.
2. Navigate to Documents:

```bash
cd ~/Documents
```

3\. Run:

```bash
md5sum extracted.jpg
```


<img width="610" height="415" alt="Screenshot 2026-12-31 181641" src="https://github.com/user-attachments/assets/6206356a-1567-4a98-b5cb-37e064218cf4" />

## **Step 5: Submit the answer**

You'll get output similar to:
<img width="1432" height="135" alt="image" src="https://github.com/user-attachments/assets/bdf6282d-1c0c-478c-92dd-9918d3d026ce" />


Your answer

Copy the **32-character MD5 hash** (the first value).

-----------------------------------------

# 3
<img width="863" height="47" alt="image" src="https://github.com/user-attachments/assets/3bbf716e-cc63-41b5-82ce-e9461553c896" />

You need to find and extract a `.txt` file hidden inside `Exercise.pcapng`, then read its contents to identify the alien's name.

Follow these steps in Wireshark.

## **Step 1: Open Exercise.pcapng**

1. Open Wireshark.
2. Load `Exercise.pcapng`.
3. Clear any existing display filters.

## **Step 2: Find the embedded text file**

1. Click **File → Export Objects**.
2. Check the available protocols, especially:
   - HTTP
   - SMB
   - TFTP

3\. Select **HTTP** first if the capture contains HTTP traffic.

<img width="460" height="560" alt="Screenshot 2026-12-31 181825" src="https://github.com/user-attachments/assets/02d8a642-49f7-4357-bb98-6504a40fccb7" />

## **Step 3: Identify the&#x20;**`.txt`**&#x20;file**

<img width="622" height="456" alt="Screenshot 2026-12-31 181843" src="https://github.com/user-attachments/assets/3edf9fb5-e1df-49be-b192-7fc81c20c847" />

1. An Export HTTP Objects window will appear.
2. Look through the **Filename** column.
3. Find a file ending in `.txt`.
<img width="622" height="466" alt="Screenshot 2026-12-31 181928" src="https://github.com/user-attachments/assets/f0b3a609-9849-4beb-9f47-6af26e44156d" />

4. Select that file.


## **Step 4: Save the text file**

1. Click **Save** or **Save As**.
2. Save it in your Documents folder.
3. Open the saved `.txt` file.

<img width="957" height="622" alt="Screenshot 2026-12-31 182013" src="https://github.com/user-attachments/assets/0663addc-9ba2-4b06-a39c-2837fda316d3" />
<img width="227" height="542" alt="Screenshot 2026-12-31 182033" src="https://github.com/user-attachments/assets/fc740034-0a88-4bbc-bb3e-a739efcce6ce" />

## **Step 5: Find the alien's name**

Read the contents of the text file. The alien's name should be mentioned there.
<img width="1222" height="786" alt="Screenshot 2026-12-31 182042" src="https://github.com/user-attachments/assets/6f67a6e3-4db0-422f-b5b9-665e453d886c" />

<img width="1422" height="107" alt="image" src="https://github.com/user-attachments/assets/0afb2762-cc27-489e-9da2-bd6af58b5e63" />

--------------------------
# 
<img width="567" height="52" alt="image" src="https://github.com/user-attachments/assets/b87fa33a-9fd1-4f60-bdb5-55f205d109a0" />
Follow these steps to find the **number of warnings** in Wireshark.

## **Step 1: Open Exercise.pcapng**

1. Open Wireshark.
2. Load `Exercise.pcapng`.

## **Step 2: Open Expert Information**

1. Go to the top menu **Analyze**.
2. Click **Expert Information**.
<img width="821" height="447" alt="Screenshot 2026-12-31 182557" src="https://github.com/user-attachments/assets/be33375f-85cf-4c71-9492-72d515a558bf" />

## **Step 3: Check Warnings**

1. An **Expert Information** window will open.
2. Look for the **Warnings** category.
3. Check the number displayed next to Warnings.

<img width="930" height="337" alt="Screenshot 2026-12-31 182625" src="https://github.com/user-attachments/assets/573ea007-dfc7-42c1-b4f1-c31513948fe7" />

## **Step 4: Submit**

Enter the number of warnings shown in the Expert Information window into TryHackMe.

<img width="543" height="107" alt="image" src="https://github.com/user-attachments/assets/0e2756da-8b8a-4e0f-baa5-7c07d20f2fa1" />

----------------------------------------------

# **🦈 Task 5 – Packet Filtering**

## **🔍 Packet Filtering**

- Wireshark provides a powerful filtering engine to narrow down network traffic and focus on specific events.
- It helps remove unnecessary traffic (noise) from packet captures.

### **Types of Filters**

1\. **Capture Filters:**

- Used while capturing traffic.
- Capture only packets that match the applied filter.

2\. **Display Filters:**

- Used after capturing traffic.
- Display only packets that match the applied filter.
- Do not remove packets from the original capture file.

* Filters are queries designed for protocols supported by Wireshark.
* Traffic can be filtered in two ways:
  - Using filter queries.
  - Using the right-click menu.

Golden Rule

**"If you can click on it, you can filter and copy it."**

## **🎯 Apply as Filter**

- The most basic way to filter traffic.
- Select a field/value inside a packet.
- Right-click and select **Apply as Filter** or use **Analyse → Apply as Filter**.
- Wireshark applies a filter for that specific value.
- The status bar displays:
  - Total number of packets.
  - Number of displayed packets.

<img width="1392" height="697" alt="image" src="https://github.com/user-attachments/assets/fc5f9a78-2447-4e14-9ed8-0b23a0c6e30f" />

-----------------------
## **🔗 Conversation Filter**

- Apply as Filter filters only a single selected field/value.
- Conversation Filter displays all packets related to a particular communication.
- It focuses on related IP addresses and port numbers while hiding unrelated packets.
- Useful for investigating a specific conversation.
- Access it using:
  - Right-click → Conversation Filter.
  - **Analyse → Conversation Filter**.

<img width="1148" height="712" alt="image" src="https://github.com/user-attachments/assets/dd19b6e9-ba63-4388-9ecf-26d101ed3882" />

----------------------------
## **🎨 Colourise Conversation**

- Highlights packets belonging to the same conversation.
- Unlike Conversation Filter, it does **not** hide packets or reduce the displayed packet count.
- Works with Wireshark's colouring rules.
- Access it using:
  - Right-click → Colourise Conversation.
  - **View → Colourise Conversation**.
- To undo the highlighting, select **View → Colourise Conversation → Reset Colourisation**.

<img width="1157" height="711" alt="image" src="https://github.com/user-attachments/assets/37a5dbd9-5ae0-4efe-8c9b-151e7b0b3575" />
<img width="1147" height="317" alt="image" src="https://github.com/user-attachments/assets/17ede1f2-bd55-409c-b829-957f829caf92" />

----------------------------
## **🛠️ Prepare as Filter**

- Similar to Apply as Filter.
- Helps create display filters using the right-click menu.
- Unlike Apply as Filter, it does not immediately apply the filter.
- It adds the required query to the Display Filter Bar.
- Press **Enter** to execute the filter.
- You can also combine filter conditions using:
  - **... and ...**
  - **... or ...**
<img width="1141" height="675" alt="image" src="https://github.com/user-attachments/assets/93aa5634-f53f-48c4-96ba-02f5bb03e2d0" />

----------------------------------
## **📊 Apply as Column**

- Adds a selected packet field as a new column in the Packet List Pane.
- Access it using:
  - Right-click → Apply as Column.
  - **Analyse → Apply as Column**.
- Helps compare and examine a specific field across multiple packets.
- Columns can be enabled or disabled by clicking the top of the Packet List Pane.

<img width="1155" height="705" alt="image" src="https://github.com/user-attachments/assets/2ca7b833-9ea8-4a15-858a-3b526806d5b3" />

---------------------------------
## **🔄 Follow Stream**

- Wireshark normally displays data in individual packet portions.
- Follow Stream reconstructs the communication and displays raw traffic as it appears at the application level.
- Helps analysts understand the complete communication and investigate events.
- Can reveal unencrypted information such as:
  - Usernames
  - Passwords
  - Transferred data

<img width="1192" height="718" alt="image" src="https://github.com/user-attachments/assets/83bdc6c1-9b9e-4cca-8935-ca1778d445d8" />

### **Available Stream Types**

- TCP Stream
- UDP Stream
- HTTP Stream

**How stream data is displayed:**

- **Blue:** Data originating from the server.
- **Red:** Data originating from the client.
- Access it using:
  - Right-click → Follow Stream.
  - **Analyse → Follow TCP/UDP/HTTP Stream**.
<img width="1153" height="702" alt="image" src="https://github.com/user-attachments/assets/dbd46450-3c06-4dea-9df5-e74513d82667" />

**Important:**

- Wireshark automatically creates and applies a display filter when you follow a stream.
- The displayed packet count changes because only packets belonging to that stream are shown.
- Click the **X button** on the right side of the Display Filter Bar to remove the filter and display all packets again.

## **⌨️ Simple Display Filter Queries**

- Display filters can quickly narrow down large packet captures.
- Enter the filter query in the **Display Filter Bar** and press Enter or click the arrow button.

### **1. Filter by Protocol Name**

- Enter the protocol name directly into the Display Filter Bar.
- Example:

```plaintext
http
```

\- Other supported protocol filter examples:

```plaintext
arp
dhcp
ftp
smtp
pop
imap
```
<img width="1156" height="365" alt="image" src="https://github.com/user-attachments/assets/6b0ff553-ea0d-4e24-b59a-ecf98c8b2898" />
<img width="1158" height="365" alt="image" src="https://github.com/user-attachments/assets/b082e7d4-5cca-49c3-b771-d9911275ce02" />

-----------------------------
### **2. Filter by Protocol Port Number**

Use the following syntax:

**TCP:**

```plaintext
tcp.port == <port_number>
```

**UDP:**

```plaintext
udp.port == <port_number>
```

Example: To display HTTP traffic using TCP port 80:

```plaintext
tcp.port == 80
```

<img width="1142" height="368" alt="image" src="https://github.com/user-attachments/assets/810ff812-1517-4d6a-afcd-2b2b74c2bc8d" />

------------------------------------------
### **3. Filter by IP Address**

- Use `ip.addr` to filter packets related to a specific IPv4 address.
- Syntax:

```plaintext
ip.addr == <IP_address>
```

Example:

```plaintext
ip.addr == 192.168.1.2
```
<img width="1142" height="367" alt="image" src="https://github.com/user-attachments/assets/673ac33c-9c99-4912-814b-e98503550f76" />

\- This displays packets where the specified IP address appears as either the source or destination.

-------------------------------------
## **📌 Quick Revision**

| Feature                | Purpose                                                  |
| ---------------------- | -------------------------------------------------------- |
| Apply as Filter        | Filters a selected field/value.                          |
| Conversation Filter    | Displays packets belonging to a conversation.            |
| Colourise Conversation | Highlights related packets without hiding others.        |
| Prepare as Filter      | Prepares a filter query without applying it immediately. |
| Apply as Column        | Adds a selected field as a column.                       |
| Follow Stream          | Reconstructs application-level communication.            |
| Display Filter         | Filters packets shown in Wireshark.                      |
| Capture Filter         | Filters packets during capture.                          |


----------------------------------

# HANDS ON PRACTICAL CHALLENGE 
# 1
<img width="671" height="123" alt="image" src="https://github.com/user-attachments/assets/2285e902-96f8-4f06-8f18-29ddb0d28008" />

Follow these steps to find the exact filter query.

## **Step 1: Open Exercise.pcapng**

1. Open Wireshark.
2. Load `Exercise.pcapng`.
3. Clear any existing display filter.

## **Step 2: Go to Packet 4**

1. Press `Ctrl + G`.
2. Enter `4`.
3. Click **Go**.

## **Step 3: Find Hypertext Transfer Protocol**

1. Look at the **Packet Details Panel** (middle section).
2. Find **Hypertext Transfer Protocol**.
3. Right-click on it.
<img width="955" height="387" alt="Screenshot 2026-12-31 203345" src="https://github.com/user-attachments/assets/c5660f3f-f12f-48cf-afb8-edda7184899a" />

## **Step 4: Apply as Filter**

1. Hover over **Apply as Filter**.
2. Select **Selected** from the submenu.
<img width="947" height="526" alt="Screenshot 2026-12-31 203359" src="https://github.com/user-attachments/assets/dfcd03c4-0c28-4b2b-8f4e-2b38c6bc6f3d" />

## **Step 5: Read the filter query**

Look at the **Display Filter Bar** at the top of Wireshark.

The filter query should be:

```wireshark
http
```
<img width="961" height="123" alt="Screenshot 2026-12-31 203418" src="https://github.com/user-attachments/assets/51dc7076-7f7d-47ef-90cb-0da12569eec8" />

<img width="1217" height="182" alt="image" src="https://github.com/user-attachments/assets/51e0b81d-af1f-4a64-a44c-5cdb04fd03c2" />

---------------------------------------

# 2
<img width="318" height="33" alt="image" src="https://github.com/user-attachments/assets/b7b78b4d-60ee-4bf8-b361-dcd349311d06" />

<img width="645" height="57" alt="Screenshot 2026-12-31 203532" src="https://github.com/user-attachments/assets/34a0bd0d-8220-405d-9a69-2916e1ae8d82" />

<img width="812" height="91" alt="image" src="https://github.com/user-attachments/assets/8055392a-d200-4507-8792-0e88634e7ac7" />

---------------------------------------

# 3

<img width="608" height="65" alt="image" src="https://github.com/user-attachments/assets/5b3b2d7e-690b-4468-b7c3-c236f0775623" />

You need to inspect the HTTP conversation in packet 33790 and count the artists listed in the web server's response.

## **Step 1: Go to Packet 33790**

1. Open `Exercise.pcapng` in Wireshark.
2. Press `Ctrl + G`.
3. Enter `33790`.
4. Click **Go**.

<img width="1917" height="207" alt="Screenshot 2026-12-31 203656" src="https://github.com/user-attachments/assets/9c8d2473-ca54-4c65-a586-12b90a52ec12" />

## **Step 2: Follow the HTTP Stream**

1. Right-click packet **33790** in the Packet List Pane.
2. Select **Follow**.
3. Go to File → Export Objects → HTTP.

<img width="1265" height="412" alt="Screenshot 2026-12-31 204749" src="https://github.com/user-attachments/assets/9bfdcba7-97fa-4fbc-be88-1e41bad073e2" />

## **Step 3: Inspect the Web Server Response**

A new **Follow HTTP Stream** window will open.

1. You will see client and server communication.
2. Look for the **HTTP response** sent by the web server.
3. Find the HTML content containing the artists list.
4. Look for artist names or links such as:

```html
<a href="artists.php?artist=1">Artist Name</a>
```
<img width="748" height="633" alt="Screenshot 2026-12-31 204424" src="https://github.com/user-attachments/assets/4b70b8c5-a608-4005-ae8c-02581a91652e" />

## **Step 4: Count the Artists**

1. Scroll through the server's response.
2. Identify all artist entries.
3. Count the unique artists, not repeated references.

**Important:** Don't count the number of HTTP packets. Count the artists listed in the server's response.

### **Step 5: Search for artist links**

At the bottom, locate the **Find** search box.

1. Click inside the Find box.
2. Type:

```plaintext
artists.php?artist=
```

3\. Click **Find Next**.
<img width="745" height="253" alt="Screenshot 2026-12-31 204915" src="https://github.com/user-attachments/assets/0db14f89-9198-456b-86d4-0e678c3f227d" />

### **Step 6: Count artist entries**

You should find HTML links similar to:

```html
<a href="artists.php?artist=1">Artist Name</a>
<a href="artists.php?artist=2">Artist Name</a>
```
<img width="750" height="142" alt="Screenshot 2026-12-31 204928" src="https://github.com/user-attachments/assets/edd7a237-085f-4f47-b71f-102f7c89d0dc" />

<img width="746" height="127" alt="Screenshot 2026-12-31 204939" src="https://github.com/user-attachments/assets/537077a5-2b32-4b12-a021-eeb0e11bcd04" />

1. Keep clicking **Find Next**.
2. Note each unique artist ID.
3. Continue until no more matches are found.

<img width="1217" height="110" alt="image" src="https://github.com/user-attachments/assets/9233a0c1-e152-4038-b84b-f09dfdde49e6" />

------------------------------------

# 4
<img width="302" height="42" alt="image" src="https://github.com/user-attachments/assets/b755adf8-2402-41a2-a777-da7c0aaecede" />

### STEP 1: Find: artists.php?artist=2

<img width="735" height="102" alt="Screenshot 2026-12-31 205011" src="https://github.com/user-attachments/assets/450568fe-7e01-4160-9122-94b1074d3bdd" />

<img width="355" height="82" alt="image" src="https://github.com/user-attachments/assets/100e8e17-321a-4034-8da7-588cedc6e9cf" />

