## **Task 1: Introduction to Operating System Security**

### **1. What is an Operating System (OS)?**

- An **Operating System (OS)** is software that acts as a bridge between computer hardware and applications.
- It manages hardware and allows applications to use hardware resources.
- Without an OS, applications cannot directly interact with computer hardware.

**Examples:** Windows, macOS, Linux, Android, iOS and Chrome OS.

### **2. Computer Hardware**

- Hardware refers to the physical parts of a computer that we can touch.
- Examples:
  - Monitor
  - Keyboard and Mouse
  - Printer
  - USB Flash Drive
  - Motherboard
  - CPU (Central Processing Unit)
  - RAM (Random Access Memory)
  - HDD / SSD (Storage Devices)

### **3. Relationship Between Hardware, OS and Applications**

The OS acts as a middle layer between hardware and applications.

**Structure:**

1. Applications – Firefox, Chrome, WhatsApp, Telegram.
2. Operating System – Windows, Linux, macOS.
3. Hardware – CPU, RAM, Keyboard, Storage.
<img width="1166" height="422" alt="image" src="https://github.com/user-attachments/assets/77eb436e-c788-4e26-b13f-2ded488f0271" />

**Remember:** Applications run on the OS, and the OS manages access to hardware.

### **4. Types of Operating Systems**

| Operating System    | Designed For                   |
| ------------------- | ------------------------------ |
| Windows 11          | Personal Computers             |
| macOS               | Laptops and Desktops           |
| Android             | Smartphones                    |
| iOS                 | Smartphones                    |
| Windows Server 2022 | Servers                        |
| IBM AIX             | Servers                        |
| Oracle Solaris      | Servers                        |
| Linux               | Personal Computers and Servers |

<img width="787" height="462" alt="image" src="https://github.com/user-attachments/assets/637a8764-e2f7-4fba-8825-0efe44f7fb15" />

### **5. Why is OS Security Important?**

Our devices store confidential and personal information.

**Smartphone Data:**

- Private conversations and photos.
- Emails and saved passwords.
- Banking applications.

**Computer Data:**

- University and work-related files.
- Personal documents and ID copies.
- Emails and saved passwords.
- Photos and other personal files.

**Therefore:** An operating system must be secured to prevent unauthorized access and protect personal data.

### **6. Three Pillars of Information Security (CIA Triad)**

**1. Confidentiality**

Ensures private information is accessible only to authorized people.

Example: Password-protecting personal files.

**2. Integrity**

Ensures data is accurate and not modified or tampered with without authorization.

Example: Preventing unauthorized changes to files.

**3. Availability**

Ensures systems and data are accessible whenever authorized users need them.

Example: Keeping a computer operational and accessible.

### **7. Important Question**

**Which of the following is NOT an operating system?**
●AIX

●Android

●Chrome OS

●Solaris

●Thunderbird

Answer: **Thunderbird**

- Thunderbird is an email client used to send, receive and manage emails.
- It is an application, not an operating system.

----------------------
## **Task 2: Common Examples of OS Security**

### **1. Three Main Security Areas**

Security protects systems against attacks targeting:

1. **Confidentiality** – Preventing unauthorized access to information.
2. **Integrity** – Preventing unauthorized modification of data.
3. **Availability** – Ensuring systems and data remain accessible.

### **2. Common OS Security Weaknesses**

Three major weaknesses targeted by attackers:

- Authentication and Weak Passwords
- Weak File Permissions
- Malicious Programs

### **3. Authentication and Weak Passwords**

**Authentication:** The process of verifying a user's identity before granting access to a system.

**Three Methods of Authentication:**

| Method             | Meaning                  | Example             |
| ------------------ | ------------------------ | ------------------- |
| Something you know | Information you remember | Password, PIN       |
| Something you are  | Your biological identity | Fingerprint         |
| Something you have | Something you possess    | Phone receiving OTP |

**Why are passwords attacked?**

- Users choose easy-to-guess passwords.
- Reuse the same password across multiple websites.
- Use personal information like names and birth dates.
- Attackers exploit these predictable choices.

**Examples of commonly used weak passwords (NCSC Top 20):**

| Password Pattern  | Examples                 |
| ----------------- | ------------------------ |
| Number sequences  | 123456, 12345, 123456789 |
| Dictionary words  | password, monkey, dragon |
| Keyboard patterns | qwerty, qwertyuiop       |
| Repeated numbers  | 111111, 000000           |
| Common phrases    | iloveyou                 |

**Protection:**

- Use long and unique passwords.
- Avoid personal information and predictable patterns.
- Never reuse passwords across accounts.
- Use a password manager.

**Remember:** A password that looks complicated can still be weak if it follows a predictable keyboard pattern.

### **4. Weak File Permissions**

**File Permissions:** Rules that determine who can access, read, write or modify a file.

**Principle of Least Privilege (PoLP):**

- Give users only the permissions they need to perform their work.
- Do not provide unnecessary access to files or systems.

**Example:** A college assignment folder should only be accessible to authorized students and teachers, not everyone publicly.

**Risks of Weak File Permissions:**

1. **Confidentiality Attack:** Unauthorized users can read private files.
2. **Integrity Attack:** Unauthorized users can modify or delete files.

**Protection:** Apply proper file permissions and restrict access to authorized users.

### **5. Malicious Programs**

**Malicious Programs (Malware):** Software designed to harm a system, steal information or gain unauthorized access.

Depending on the type, malware can attack all three security pillars.

**Examples:**

**A. Trojan Horse**

- Malware that disguises itself as legitimate software.
- Can provide attackers with unauthorized access to a system.
- Attackers may read, steal or modify files.

**B. Ransomware**

- Malware that encrypts the victim's files.
- Encrypted files become unreadable without the decryption key.
- Attackers demand money (ransom) to provide a way to restore access.

**Impact:** Mainly attacks **Availability**, as users lose access to their files.

### **Task Question**

**Which password is hardest to guess based on the top 20 list?**

<img width="843" height="870" alt="image" src="https://github.com/user-attachments/assets/562ec30f-2b4f-4e5d-abc8-17038b9491ec" />
<img width="821" height="803" alt="image" src="https://github.com/user-attachments/assets/db4666fd-9f8d-4ec1-a8c7-0cb4239392e6" />

Correct Answer: LearnM00r

**Explanation:**

- `iloveyou` – Present in the top 20 list.
- `1q2w3e4r5t` – Present in the top 20 list.
- `qwertyuiop` – Present in the top 20 list.
- `LearnM00r` – Not present in the top 20 list.

**Note:** LearnM00r is the correct answer among these options, but replacing letters with numbers (00 instead of oo) does not automatically make a password secure.

-------------------
## **Task 3: Practical Example of OS Security**

### **1. Objective of the Practical**

- Understand how attackers gain access to a Linux system.
- Identify user accounts and their passwords.
- Learn basic Linux commands.
- Understand privilege escalation.
- Explore how weak passwords can compromise system security.

### **2. Set Up Virtual Environment**

Two machines are required:

| Machine     | Purpose                                     |
| ----------- | ------------------------------------------- |
| AttackBox   | Attacker's machine used to execute commands |
| Lab Machine | Target Linux system being tested            |

**Steps:**

1. Click **Start AttackBox**.
2. Click **Start Lab Machine**.
3. Wait 1–2 minutes for both machines to load.
4. Open the AttackBox terminal.
5. Execute all practical commands in this terminal.

### **3. Understanding the Attack**

The attacker attempts to:

1. Discover a valid username.
2. Guess the user's password.
3. Gain access to the target Linux system.
4. Escalate privileges to gain administrator access.

**Administrator accounts:**

| Operating System | Administrator Account |
| ---------------- | --------------------- |
| Linux            | root                  |
| Android          | root                  |
| Apple systems    | root                  |
| Windows          | administrator         |

**Privilege Escalation:** The process of gaining higher permissions than initially assigned.

### **4. Connecting to a Remote Linux System (SSH)**

**SSH (Secure Shell):** A protocol used to securely connect to and manage a remote computer.

**Command:**

```
ssh sammie@MACHINE_IP
```

- `ssh` – Starts an SSH connection.
- `sammie` – Target username.
- `MACHINE_IP` – IP address of the target machine.

**Login credentials used in the practical:**

- Username: `sammie`
- Password: `dragon`

**First-time SSH connection:**

- A host authenticity warning may appear.
- Type `yes` and press Enter.
- Enter the password when prompted.
<img width="956" height="836" alt="image" src="https://github.com/user-attachments/assets/e32dece6-8136-4274-9f42-94f3a9528604" />

Note: SSH password characters are not displayed while typing. This is normal.

### **6. Practical Execution and Observations**

**A. Check Current User**

```
whoami
```

Output:
<img width="687" height="95" alt="image" src="https://github.com/user-attachments/assets/898f56a0-f8a1-4089-a463-2fbe92de5886" />

Observation: Confirms that we are logged in as Sammie.

**B. List Files**

```
ls
```

Output:
<img width="742" height="56" alt="image" src="https://github.com/user-attachments/assets/9c750cc3-64ca-46c2-8cfa-75b71239f070" />


Observation: Displays files and directories in the current directory.

**C. Read a File**

```
cat draft.md
```
<img width="946" height="142" alt="image" src="https://github.com/user-attachments/assets/8d303204-9ee7-4dc5-a5bd-faafe703e9f4" />

Observation: Displays the contents of `draft.md`.

**D. View Command History**

```
history
```
<img width="725" height="772" alt="image" src="https://github.com/user-attachments/assets/4ba28f3b-f0b0-40d1-a1b4-d34efdb43a07" />
<img width="305" height="348" alt="image" src="https://github.com/user-attachments/assets/87b389c5-085b-476d-839e-ebaebc1ec78b" />

Observation: Displays commands previously executed by the current user.

### **7. Discovering Other User Accounts**

To identify other user accounts on a Linux system:

```
ls /home
```
<img width="547" height="60" alt="image" src="https://github.com/user-attachments/assets/9c855b44-1251-45e5-81df-90d2b02bd6e2" />

**Explanation:**

- `/home` contains the home directories of regular users.
- Each user's directory generally has the same name as their username.
- It helps identify other accounts present on the system.

**Other usernames identified in this practical:**

- `johnny`
- `linda`

### **8. Two Methods of Connecting as Another User**

**Method 1: Using SSH**

```
ssh johnny@MACHINE_IP
```
<img width="960" height="217" alt="image" src="https://github.com/user-attachments/assets/52adfe37-4473-4e99-8360-71ffcde1cced" />

- Connects directly to the remote system using Johnny's account.
- Requires Johnny's password.

**Method 2: Using SU**

```
su - johnny
```
<img width="517" height="68" alt="image" src="https://github.com/user-attachments/assets/1622edd8-cc31-410f-bda3-14ebb0b9a5ef" />

**PASSWORD- abc123**

- Switches the current session to Johnny's user account.
- Requires Johnny's password.
- The `-` option starts a login shell with Johnny's environment.
<img width="462" height="60" alt="image" src="https://github.com/user-attachments/assets/39a74db6-0e39-413e-b0a1-d7bd188cf192" />

### **Quick Revision: Commands**

| Command                 | Use                        |
| ----------------------- | -------------------------- |
| `ssh sammie@MACHINE_IP` | Remote login               |
| `whoami`                | Check current user         |
| `ls`                    | List files                 |
| `cat draft.md`          | Read file contents         |
| `history`               | View command history       |
| `ls /home`              | List user home directories |
| `ssh johnny@MACHINE_IP` | SSH login as Johnny        |
| `su - johnny`           | Switch to Johnny's account |

**Security takeaway:** Weak passwords and excessive file permissions can allow attackers to access accounts and sensitive information.

-----------------------
## **Task 3: Hands-on Practical – Linux OS Security**

### **Objective**

- Gain access to another user's account using weak passwords.
- Explore command history to discover sensitive information.
- Escalate privileges from a normal user to root.
- Retrieve the hidden flag.

### **Practical 1: Login as Johnny**

**Step 1: Connect to Johnny's account using SSH.**

```
ssh johnny@MACHINE_IP
```
<img width="991" height="848" alt="Screenshot 2026-12-22 001405" src="https://github.com/user-attachments/assets/efd6bbdc-c558-4274-bdbb-0ee71a5f420d" />

**Step 2: Try the first seven passwords from Task 2.**

1. `123456`
2. `123456789`
3. `qwerty`
4. `password`
5. `111111`
6. `12345678`
7. `abc123`

Successful Password: abc123

**Observation:** Successfully logged in to Johnny's account using a weak password.

### **Practical 2: Find Root Password**

**Step 1: Check Johnny's command history.**
<img width="925" height="476" alt="Screenshot 2026-12-22 001430" src="https://github.com/user-attachments/assets/73d2f713-fa7b-4744-8c99-16e1c842dbdb" />

```
history
```

**Observation:** Displays previously executed commands. Johnny mistakenly entered the root password instead of a command.

Root Password: happyHack!NG

### **Practical 3: Privilege Escalation**

**Step 1: Switch to the root account.**

```
su - root
```
<img width="522" height="51" alt="Screenshot 2026-12-22 001457" src="https://github.com/user-attachments/assets/4b901362-314a-4737-987e-e7cad8514369" />

Enter the root password:

```
happyHack!NG
```

**Observation:** Successfully switched from Johnny's account to the root account.

### **Practical 4: Retrieve the Hidden Flag**

**Step 1: List files in the root directory.**

```
ls /root
```
<img width="563" height="67" alt="image" src="https://github.com/user-attachments/assets/aaa3cb49-e095-4a68-a215-b9f8594bebc5" />

**Step 2: Read the flag file.**

```
cat /root/flag.txt
```
<img width="553" height="90" alt="image" src="https://github.com/user-attachments/assets/f2d4d776-c51d-4a6a-b968-81b843ad57c6" />

Flag Found

```
THM{YouGotRoot}
```

### **Final Practical Results**

| Step | Command / Action     | Result                   |
| ---- | -------------------- | ------------------------ |
| 1    | SSH login            | Connected as Johnny      |
| 2    | `su - root`          | Root access obtained     |
| 3    | `ls /root`           | Listed root directory    |
| 4    | `cat /root/flag.txt` | Retrieved flag           |



