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
