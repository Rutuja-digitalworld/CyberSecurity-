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

## HANDS ON PRACTICAL CHALLENGE

You need to open the **Capture File Properties** of `Exercise.pcapng` and read its comments. Follow these steps:

## **Step 1: Open Wireshark**

1. Start your TryHackMe Lab Machine.
2. Open Wireshark.
3. Click **File → Open**.

## **Step 2: Load Exercise.pcapng**

1. Navigate to the folder containing `Exercise.pcapng`.
2. Select `Exercise.pcapng`.
3. Click **Open**.

## **Step 3: Open Capture File Properties**

There are two ways to do this:

**Method 1 (Menu):**

1. Click **Statistics** in the top menu.
2. Select **Capture File Properties**.

**Method 2 (Shortcut through GUI):**

1. Look at the bottom-left corner of Wireshark.
2. Find the small PCAP/file information icon.
3. Click it to open Capture File Properties.

[TryHackMe  Wireshark: The Basics — Task 1 Introduction & Task 2 Tool Overview | by Haircutfish | Medium](https://images.openai.com/static-rsc-4/bmJhZy5Kf7KVCfBENx3wmfwxxEUFPrSOQUkS7Hbk7UokRDhU939S3usbCwDZZtX1U2iF9q_D3i-B7pogVtLg62JLuGD0nmvXHwrEbPqn0yvrnv8sDo9RftosdQkulpWkLrhUrjXaKCOfeFBEK95YDR44Sm3Ah3IiRiEPsMWEGNY?purpose=inline)

[medium.com](https://medium.com/%40haircutfish/tryhackme-wireshark-the-basics-task-1-introduction-task-2-tool-overview-985289ceb43f?utm_source=chatgpt.com)

## **Step 4: Read Capture File Comments**

1. A **Capture File Properties** window will appear.
2. Find the section named **Capture file comments**.
3. Read the text written inside it.
4. Look for the flag in the format `THM{...}`.

Answer location

**Statistics → Capture File Properties → Capture File Comments**

Enter the flag in the TryHackMe answer box.

If you share a screenshot of your Capture File Properties window, I can point out exactly where the flag is.

------------------------------

To find the **total number of packets** in `Exercise.pcapng`:

1. Open `Exercise.pcapng` in Wireshark.
2. Look at the **bottom status bar** of Wireshark.
3. Find the packet count displayed there (e.g., `Packets: XXXX`).

Alternatively:

1. Go to **Statistics → Capture File Properties**.
2. Look for **Number of packets**.
3. Read the total.

Enter that number in TryHackMe.

