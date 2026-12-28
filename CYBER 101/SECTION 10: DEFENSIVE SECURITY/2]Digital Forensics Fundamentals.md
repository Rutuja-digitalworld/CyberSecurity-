# **Task 1: Introduction to Digital Forensics**
<img width="853" height="588" alt="image" src="https://github.com/user-attachments/assets/f8fe3581-76c2-4392-9eb7-740e51e4d216" />

- **Forensics:** The application of methods and procedures to investigate and solve crimes.
- **Digital Forensics:** The branch of forensics that investigates cyber crimes using digital devices.
- **Cyber Crime:** Any criminal activity conducted on or using a digital device.

**Digital Forensics Process:**

- Digital devices are collected and examined after a cyber crime.
- Investigators use specialised tools and techniques to find and analyse digital evidence.
- Evidence is collected securely and examined in a digital forensics lab.
- Findings are documented and used for necessary legal action.

**Example of Digital Forensics:**

Law enforcement agencies raided a bank robber's home with proper search warrants and handed the case to the Digital Forensics Team.

The team collected and analysed digital devices, including a laptop, mobile phone, hard drive and USB.

**Evidence Found:**
<img width="686" height="720" alt="image" src="https://github.com/user-attachments/assets/5d1e072c-f925-41f9-89a8-995eb99131d1" />

- **Laptop:** A digital map of the bank used for planning the robbery and media files containing photos and videos of previous robberies.
- **Hard Drive:** Documents containing the bank's entrance and escape routes, along with details of its physical security controls.
- **Mobile Phone:** Illegal chat groups and call records related to the bank robbery.

All the collected evidence helped law enforcement agencies during legal proceedings.

**Learning Objectives:**

1. Phases of digital forensics.
2. Types of digital forensics.
3. Procedure of evidence acquisition.
4. Windows forensics.
5. Solving a forensics case.

<img width="547" height="183" alt="image" src="https://github.com/user-attachments/assets/3d5afecc-d42d-4659-86e8-ca5605ef0fcd" />

--------------------------------

# **📌 Task 2: Digital Forensics Methodology**

## **1. What is Digital Forensics Methodology?**

- The **National Institute of Standards and Technology (NIST)** defines a general process for conducting digital forensic investigations.
- NIST provides frameworks and guidelines for different areas of technology, including cybersecurity.
- According to NIST, digital forensics follows **four main phases**:

------------------------------
## **🔄 Four Phases of Digital Forensics**

<img width="780" height="286" alt="image" src="https://github.com/user-attachments/assets/95fbc871-5d86-45e1-8d03-b43235d85fe4" />

| Phase              | Description                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| 📥 **Collection**  | Collect digital evidence from devices found at the crime scene.                                         |
| 🔎 **Examination** | Filter the collected data and extract information relevant to the investigation.                        |
| 🧠 **Analysis**    | Analyse the extracted evidence and connect different pieces of information to understand what happened. |
| 📄 **Reporting**   | Prepare a detailed report containing the investigation process and findings.                            |

## **2. Four Phases of Digital Forensics**

**1. 📥 Collection**

- It is the first phase of digital forensics.
- Investigators identify and collect all possible digital devices from the crime scene.
- Examples of devices include:
  - Personal computers
  - Laptops
  - Digital cameras
  - USB drives
- Original data must not be tampered with or modified during evidence collection.
- Proper documentation of all collected items must be maintained.

**2. 🔎 Examination**

- The collected data can be very large, making it difficult to investigate everything.
- In this phase, investigators filter the data and extract only the information relevant to the case.
- For example:
  - If a digital camera contains thousands of photos, investigators may filter only the photos recorded on a specific date and time.
  - If a computer has multiple user accounts, investigators may extract data belonging to a particular user.
- The purpose is to identify useful evidence for further analysis.

**3. 🧠 Analysis**

- This is a critical phase of digital forensics.
- Investigators analyse the extracted data and connect it with other pieces of evidence to draw conclusions.
- The analysis depends on the case scenario and available evidence.
- The main objective is to identify activities related to the case and arrange them in **chronological order** (according to the sequence of time).

**4. 📄 Reporting**

- This is the final phase of digital forensics.
- Investigators prepare a detailed report containing:
  - Investigation methodology.
  - Details of collected evidence.
  - Findings from the investigation.
  - Recommendations, if required.
- The report is presented to law enforcement agencies and executive management.
- An **Executive Summary** is included so that people with different levels of technical knowledge can understand the investigation results.

**Remember the four phases:** Collection → Examination → Analysis → Reporting (CEAR).

------------------------------
## **3. 🖥️ Types of Digital Forensics**

Different types of digital forensics require different tools and techniques depending on the evidence being investigated.

<img width="733" height="672" alt="image" src="https://github.com/user-attachments/assets/b207e026-55c4-4920-a034-15422cb29180" />

**1. 💻 Computer Forensics**

- Deals with investigating computers and extracting digital evidence.
- Computers are among the most commonly used devices in cyber crimes.

**2. 📱 Mobile Forensics**

- Deals with investigating mobile devices.
- Evidence can include:
  - Call records.
  - Text messages.
  - GPS locations.
  - Other stored information.

**3. 🌐 Network Forensics**

- Deals with investigating an entire network rather than an individual device.
- The main evidence collected includes **network traffic logs**.
- Helps investigate suspicious activities and network-related incidents.

**4. 🗄️ Database Forensics**

- Deals with investigating databases where important information is stored.
- Helps identify unauthorised access, data modification and data exfiltration (unauthorised transfer of data).

**5. ☁️ Cloud Forensics**

- Deals with investigating data stored on cloud infrastructure.
- It can be challenging because limited evidence may be available directly on cloud infrastructure.

**6. 📧 Email Forensics**

- Deals with investigating emails to identify suspicious or fraudulent activities.
- Helps determine whether emails are part of:
  - Phishing campaigns.
  - Fraudulent campaigns.
<img width="1582" height="318" alt="image" src="https://github.com/user-attachments/assets/69909829-04c8-42a8-9cb4-9a048b4c2ba9" />

------------------------
# **📌 Task 3: Evidence Acquisition**

## **1. What is Evidence Acquisition?**

- **Evidence Acquisition** is the process of collecting digital evidence from devices securely without modifying or tampering with the original data.
- It is an important responsibility of the digital forensics team.
- The method of evidence acquisition depends on the type of digital device.
- Certain general practices must be followed to ensure the evidence remains authentic, reliable and legally acceptable.

## **2. Important Practices During Evidence Acquisition**

### **⚖️ 1. Proper Authorization**

- The digital forensics team must obtain permission from the relevant authorities before collecting any digital evidence.
- Collecting evidence without prior approval may make it **inadmissible in court** (not accepted as legal evidence).
- Digital evidence may contain private and sensitive information about an individual or organisation.
- Proper authorization ensures that the investigation is conducted within legal limits.

### **🔗 2. Chain of Custody**

- **Chain of Custody** is a formal document that maintains a record of all details related to digital evidence throughout the investigation.
- It helps track who collected, handled, stored and accessed the evidence.
- It ensures that evidence is not lost, modified or mishandled.

**Important details recorded in Chain of Custody:**

| Details                 | Description                                                          |
| ----------------------- | -------------------------------------------------------------------- |
| 📦 Evidence Description | Name and type of evidence collected.                                 |
| 👤 Collected By         | Name of the person who collected the evidence.                       |
| 📅 Date and Time        | Date and time when the evidence was collected.                       |
| 📍 Storage Location     | Location where each piece of evidence is stored.                     |
| 🔐 Access Records       | Date, time and details of the individuals who accessed the evidence. |

## Sample Chain Of Custody Form

<img width="615" height="773" alt="image" src="https://github.com/user-attachments/assets/092def7b-aa00-4c0d-a1e0-e74980859dae" />

<img width="727" height="862" alt="image" src="https://github.com/user-attachments/assets/6b577833-e171-4b90-87bf-83ae89071b5c" />

**Importance:**

- Maintains a proper record or trail of evidence.
- Helps preserve the integrity and reliability of evidence.
- Helps prove that the evidence has not been tampered with.
- Can be used to establish the authenticity of evidence presented in court.

## **🛡️ 3. Use of Write Blockers**
<img width="842" height="553" alt="image" src="https://github.com/user-attachments/assets/3f62aac3-075d-44d3-890f-6f1801f06f67" />

- **Write Blockers** are special devices or tools used in digital forensics to prevent any changes from being made to the original storage device during evidence acquisition.
- They allow investigators to read and collect data without modifying the original evidence.

**Example:**

Suppose investigators connect a suspect's hard drive to a forensic workstation to collect evidence.

- Background processes on the workstation may accidentally modify file timestamps on the hard drive.
- This can affect the investigation and produce incorrect results.
- By using a write blocker, any write operation to the suspect's hard drive is blocked.
- Therefore, the original data remains unchanged during evidence acquisition.

<img width="962" height="375" alt="image" src="https://github.com/user-attachments/assets/9ae56594-0dd8-4c54-99c7-16220b254a41" />

**Importance of Write Blockers:**

- Prevents accidental modification of original evidence.
- Protects file timestamps and other important data.
- Maintains the integrity of digital evidence.
- Helps investigators collect evidence safely.

<img width="1567" height="317" alt="image" src="https://github.com/user-attachments/assets/56cb43e4-980d-4008-90ba-a8eaf8c4443a" />

--------------------------

# **🖥️ Task 4: Windows Forensics**

## **🔍 Windows Forensics**

- Desktop computers and laptops are commonly collected as digital evidence because most criminal activities involve personal computer systems.
- Different devices run different operating systems.
- In Windows forensics, investigators collect and analyse **forensic images** of the operating system.
- A forensic image is a **bit-by-bit copy** of the entire operating system.
- Two types of forensic images are collected:

## **💽 1. Disk Image**

- Contains all data stored on the system's storage devices, such as **HDD and SSD**.
- **Non-volatile:** Data remains stored even after restarting or shutting down the system.
- Examples:
  - Documents and media files.
  - Internet browsing history.
  - Other stored files and data.

## **🧠 2. Memory Image**

- Contains data stored inside the system's **RAM (Random Access Memory)**.
- **Volatile:** Data is lost when the system is powered off or restarted.
- Examples:
  - Open files.
  - Running processes.
  - Current network connections.
- **Important:** Memory imaging should be prioritised and performed before shutting down or restarting the suspect's system because volatile data will be lost otherwise.

----------------------------
## **🛠️ Tools Used in Windows Forensics**

## **1. FTK Imager**

- Widely used tool for acquiring **disk images** of Windows operating systems.
- Provides a user-friendly **Graphical User Interface (GUI)**.
- Creates disk images in different formats.
- Can also analyse the contents of disk images.
- Used for both **acquisition and analysis**.
<img width="988" height="696" alt="image" src="https://github.com/user-attachments/assets/558d7615-b080-43d6-afc3-f4cb9e4cdf4d" />

## **2. Autopsy**

- Popular **open-source digital forensics platform**.
- Used to analyse previously acquired disk images.
- Provides several features during image analysis:
  - 🔎 **Keyword Search:** Searches for specific words or terms.
  - 🗑️ **Deleted File Recovery:** Recovers deleted files.
  - 📄 **File Metadata:** Examines information about files.
  - ⚠️ **Extension Mismatch Detection:** Detects differences between a file's actual content and its file extension.

🔗 [Autopsy Official Website](https://www.autopsy.com/?utm_source=chatgpt.com)

## **3. DumpIt**

- Used to acquire **memory images** from Windows operating systems.
- Uses a **Command-Line Interface (CLI)**.
- Creates memory images using a few commands.
- Supports memory image creation in different formats.

🔗 [DumpIt – Memory Dump Tool](https://www.toolwar.com/2014/01/dumpit-memory-dump-tools.html?utm_source=chatgpt.com)

## **4. Volatility**

- Powerful **open-source tool** used to analyse memory images.
- Provides various plugins to examine different memory artifacts.
- Each artifact can be analysed using a specific plugin.
- Supports multiple operating systems:
  - Windows
  - Linux
  - macOS
  - Android

🔗 [Volatility Official Website](https://volatilityfoundation.org/?utm_source=chatgpt.com)

## **📝 Note**

\- Various other tools are also used to acquire and analyse disk and memory images of Windows operating systems.

## **📌 Quick Revision**

| Tool       | Main Purpose                        |
| ---------- | ----------------------------------- |
| FTK Imager | Disk image acquisition and analysis |
| Autopsy    | Disk image analysis                 |
| DumpIt     | Memory image acquisition            |
| Volatility | Memory image analysis               |

<img width="1587" height="217" alt="image" src="https://github.com/user-attachments/assets/0eb7fea8-e6cb-4572-9d99-06e617745710" />

--------------------------------------

# **🕵️ Task 5: Practical Example of Digital Forensics**

## **🔍 Introduction**

- Every activity performed on digital devices (smartphones, computers, etc.) leaves digital traces.
- These traces can be used as **digital evidence** during investigations.
- Digital forensics helps investigators extract useful information from files and their metadata.

## **📂 Case Study: Kidnapping of Gado**

- Gado, a cat, has been kidnapped.
- The kidnapper sent a document containing their demands in **MS Word format**.
- The document was converted into PDF format, and the image from the original Word document was extracted for investigation.
- The provided files can be inspected using the **AttackBox**.

## **💻 Setting Up the AttackBox**

- Start the AttackBox from the TryHackMe room.
- Open a new terminal.
- Navigate to the directory containing the case files:

```bash
cd /root/Rooms/introdigitalforensics
```

<img width="888" height="115" alt="image" src="https://github.com/user-attachments/assets/767a8f6d-d944-4270-8131-d0f6f29743d8" />

## **📑 File Metadata**

- **Metadata** is information stored about a file.
- Even simple text files (TXT) contain metadata such as:
  - File creation date.
  - Last modification date.
- Advanced editors like **MS Word** store additional metadata.
- Metadata can be viewed using:
  - Official file viewers/editors.
  - Digital forensic tools.
- Converting a document into another format (e.g., PDF) can preserve most of its original metadata, depending on the PDF writer used.

## **🛠️ PDF Metadata Using pdfinfo**

## GIVEN DATA FOR CASE STUDY
<img width="1422" height="722" alt="image" src="https://github.com/user-attachments/assets/04bb615f-b774-4163-ab12-b424c4035919" />

<img width="1422" height="722" alt="image" src="https://github.com/user-attachments/assets/220bfbef-b900-4cf0-8bca-a88658acbf48" />

### **What is pdfinfo?**

- `pdfinfo` is a command-line tool used to display metadata of PDF files.
- It displays information such as:
  - Title and subject.
  - Author.
  - Creator and producer.
  - Creation date.
  - Modification date.
  - Number of pages.
  - File size.

### **Command**

```bash
pdfinfo DOCUMENT NAME.pdf
```

<img width="973" height="623" alt="Screenshot 2026-12-27 204954" src="https://github.com/user-attachments/assets/1690f274-475b-43f1-9ec8-d5c1e5ba5c85" />


### **Installation (Kali Linux)**

If `pdfinfo` is not installed:

```bash
sudo apt install poppler-utils
```

*Note: AttackBox already has pdfinfo installed.*

## **📸 Photo EXIF Data**

### **What is EXIF?**

- **EXIF (Exchangeable Image File Format)** is a standard used to store metadata in image files.
- When a photo is taken using a smartphone or digital camera, information gets embedded in the image.

### **Information Stored in EXIF**

- 📱 Camera or smartphone model.
- 📅 Date and time when the photo was captured.
- 📷 Camera settings:
  - Focal length.
  - Aperture.
  - Shutter speed.
  - ISO settings.
- 📍 GPS coordinates (latitude and longitude), which can reveal where the photo was taken.

## **🛠️ Reading EXIF Data Using ExifTool**

### **What is ExifTool?**

- `exiftool` is a command-line tool used to read and write metadata in different file types, such as JPEG images.
- It helps investigators examine information embedded in digital images.

### **Command**

```bash
exiftool IMAGE NAME.jpg
```

<img width="993" height="717" alt="Screenshot 2026-12-27 204859" src="https://github.com/user-attachments/assets/2205e285-c5d9-453a-ab47-9b842c59cf48" />

<img width="918" height="221" alt="Screenshot 2026-12-27 205224" src="https://github.com/user-attachments/assets/d77a82af-3b01-483e-9c16-81cbb17a9409" />


### **🔎 Finding Location Using GPS Coordinates**

- GPS coordinates contain the **latitude and longitude** of the photo's location.
- Investigators can search these coordinates on online maps to identify where the photo was taken.
- Supported map services include:
  - [Google Maps](https://www.google.com/maps?utm_source=chatgpt.com)
  - [Microsoft Bing Maps](https://www.bing.com/maps?utm_source=chatgpt.com)

### **Converting Coordinates for Map Search**

- Replace `deg` with the degree symbol `°`.
- Remove unnecessary spaces.

**Example:**

```plaintext
51°30'51.9"N 0°05'38.7"W
```

\- Enter the converted coordinates into the map search bar to locate the street where the photo was taken.

<img width="1907" height="910" alt="Screenshot 2026-12-27 205138" src="https://github.com/user-attachments/assets/59a7c893-360a-46ef-9bf5-098e1f6aa17f" />

<img width="1582" height="442" alt="image" src="https://github.com/user-attachments/assets/3d696675-ed37-42f0-bb70-812710431b30" />
