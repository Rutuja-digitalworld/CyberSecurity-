# **Task 1 – Introduction**

### **Linux CLI Basics**

**What is Linux?**

Linux is an operating system widely used in cybersecurity. It powers servers, security tools, and hacking environments.

**What is CLI?**

CLI stands for **Command-Line Interface**. It allows users to interact with the operating system by typing commands in a terminal instead of using a graphical interface (GUI).

**Why is Linux important in Cybersecurity?**

- Used to run cybersecurity tools.
- Helps manage servers and systems.
- Used for system administration and troubleshooting.
- Helps investigate security incidents.
- Provides tools for security testing.

**What will this room teach us?**

- Navigating the Linux operating system.
- Understanding and using the terminal.
- Executing basic Linux commands.
- Performing hands-on tasks.
- Getting help using Linux manual pages.

--------------------------------

# **Task 2 – Navigation Mission: "Find the Missing Notes" **

### **1. Introduction**

The Linux Terminal is a text-based interface used to control a Linux system by typing commands.

**Why do cybersecurity professionals use the Terminal?**

- Faster than using a graphical interface.
- Provides more control over the system.
- Many cybersecurity tools run through the terminal.

# **2. Basic Linux Navigation Commands**

## 1.&#x20;**`pwd`**&#x20;– Print Working Directory

Displays the current directory (location).
<img width="1557" height="165" alt="image" src="https://github.com/user-attachments/assets/8d7362a0-1f31-4b9f-a66c-0d3a96903764" />

```
pwd
```

Example output:

```
/home/ubuntu
```

## 2.&#x20;**`ls`**&#x20;– List Directory Contents**

Displays files and folders in the current directory.
<img width="1538" height="182" alt="image" src="https://github.com/user-attachments/assets/5042a5c0-8172-4d66-b61f-60e82fdfc63f" />

```
ls
```

## 3.&#x20;**`ls -l`**&#x20;– Detailed Listing**

Displays detailed information about files and directories, including:

- Permissions
- File size
- Owner and group
- Last modification date

<img width="1313" height="558" alt="image" src="https://github.com/user-attachments/assets/8b680348-3a7b-4b6e-85ec-ad95fd48711b" />

```
ls -l
```

## 4.&#x20;**`ls -al`**&#x20;– Show Hidden Files**

Displays all files, including hidden files.
<img width="1542" height="558" alt="image" src="https://github.com/user-attachments/assets/21a2a1c1-97ec-42c1-9458-451c900cda87" />

```
ls -al
```

*Note:* Hidden files in Linux start with a dot (`.`) and are hidden by default.

## 5.&#x20;**`cd`**&#x20;– Change Directory**

Used to move from one directory to another.
<img width="1537" height="182" alt="image" src="https://github.com/user-attachments/assets/5a1256ed-105a-4c11-971e-d3d1b77e04c1" />

```
cd Documents
```

## 6.&#x20;**`cd ..`**&#x20;– Move Back One Directory**

Moves one level up in the directory structure.
<img width="1542" height="185" alt="image" src="https://github.com/user-attachments/assets/147b75d7-8a05-4c9e-ad79-87ce6050cce0" />

```
cd ..
```

## 3. Finding Files Using&#x20;`find`

The `find` command searches for files and directories within a specified location.

**Syntax:**

```
find <starting_point> -name <filename>
```

Example:
<img width="1550" height="157" alt="image" src="https://github.com/user-attachments/assets/5afb716d-0f96-44f6-a291-9f753f198788" />

```
find ~ -name mission_brief.txt
```

- `find` – Searches for files.
- `~` – Represents the home directory.
- `-name` – Searches using the specified filename.

**Output:**

```
/home/ubuntu/Documents/.research/archive/mission_brief.txt
```

This command displays the complete path of the file.

## **4. Reading Files Using&#x20;**`cat`

The `cat` command displays the contents of a file in the terminal.
<img width="1552" height="488" alt="image" src="https://github.com/user-attachments/assets/4acface4-62c8-4974-8246-bfb77f3fe202" />

**Syntax:**

```
cat <filename>
```

Example:

```
cat mission_brief.txt
```

It displays the text written inside the file.

# HANDS ON PRACTICAL 
<img width="1567" height="256" alt="image" src="https://github.com/user-attachments/assets/eaed74dc-8684-4db2-a9a7-af11f7d9855a" />

**Step 1: Find the mission file**

```
find ~ -name mission_brief.txt
```

Output:

```
/home/ubuntu/Documents/.research/archive/mission_brief.txt
```
<img width="922" height="615" alt="Screenshot 2026-12-20 212856" src="https://github.com/user-attachments/assets/fbe8192b-4216-480c-9c78-f790fc021ac2" />

**Step 2: Read the file**

```
cat /home/ubuntu/Documents/.research/archive/mission_brief.txt
```

**Step 3: Find the hidden flag**

Look at the last line of the output.

```
FLAG:MISSION-FOUND
```

**Step 4: Submit answers**

1. Full path: `/home/ubuntu/Documents/.research/archive/mission_brief.txt`
2. Flag: `MISSION-FOUND`

Task 2 Completed

-------------------

# **Task 3 – Investigating the System**

## **1. Objective**

The objective of this task is to collect basic system information using Linux commands, including:

- Logged-in username
- Kernel version
- Total disk space
- Linux distribution name

## **2. Hands-on Practical**

### **Step 1: Check Logged-in User –&#x20;**`whoami`
<img width="1541" height="152" alt="image" src="https://github.com/user-attachments/assets/34fe5799-6eb2-4e42-9016-832961949688" />

**Command:**

```
whoami
```

**Observation:** The currently logged-in user is `ubuntu`.

### **Step 2: Check Kernel and System Information –&#x20;**`uname -a`

**Command:**

```
uname -a
```
<img width="921" height="83" alt="Screenshot 2026-12-20 213025" src="https://github.com/user-attachments/assets/02677045-8435-4348-9684-e655df08d262" />

**Observation:**

- Kernel name: Linux
- Hostname: tryhackme
- Kernel version: `6.14.0-1018-aws`
- Architecture: x86_64
- Operating system type: GNU/Linux

### **Step 3: Check Disk Space –&#x20;**`df -h`

**Command:**

```
df -h
```
<img width="675" height="285" alt="Screenshot 2026-12-21 001136" src="https://github.com/user-attachments/assets/8312305d-7414-4488-945c-a46c8e74d7fb" />

**Observation:**

- Total disk space: 68 GB
- Used space: 11 GB
- Available space: 58 GB
- Disk usage: 16%

**Note:** The `-h` option displays disk sizes in human-readable format (GB, MB).

### **Step 4: Find Linux Distribution Information**

Navigate to the `/etc` directory:

Linux stores configuration and informational files in the /etc directory. To practice navigating and reading files, head into /etc by running cd /etc and then list what’s inside: ls


<img width="1540" height="392" alt="image" src="https://github.com/user-attachments/assets/47b66b61-4301-45fc-946c-4114a96dda3e" />

```
cd /etc
```

List the files:

```
ls
```
----------------

os-release file that almost every Linux system contains: cat os-release

Read the operating system information:
<img width="1548" height="561" alt="image" src="https://github.com/user-attachments/assets/e6258986-4df2-4eeb-83c0-18f33eacbc29" />

```
cat os-release
```

**Observation:** The Linux distribution is Ubuntu 24.04.1 LTS.

## **3. Mini Challenge – Finding day1_report.txt**

<img width="1567" height="577" alt="image" src="https://github.com/user-attachments/assets/40be0271-bba7-4fb0-b6f0-a798385ad773" />

**Objective:** Locate and read a file when only its filename is known.
<img width="917" height="831" alt="Screenshot 2026-12-21 002425" src="https://github.com/user-attachments/assets/5c14768c-1178-46cd-a200-923e61521820" />

**Step 1: Search for the file**

```
find ~ -name day1_report.txt
```

**Step 2: Read the file using its full path**

```
cat /home/ubuntu/.logs/archive/day1_report.txt
```

**Observation:** The file was successfully located inside the hidden `.logs` directory and its contents were displayed using `cat`.

### **4. Final Answers**

| Question             | Answer                                       |
| -------------------- | -------------------------------------------- |
| Logged-in username   | ubuntu                                       |
| Kernel version       | 6.14.0-1018-aws                              |
| Total disk space     | 68G                                          |
| Available disk space | 58G                                          |
| Linux distribution   | Ubuntu 24.04.1 LTS                           |
| Report file path     | `/home/ubuntu/.logs/archive/day1_report.txt` |
| Hidden flag          | `END-OF-DAY1`                                |

Task 3 Completed

---------------
# MEGA REVISION 
# **Linux CLI Basics – Complete Command Cheat Sheet**

Tasks 1, 2 & 3 · All commands covered so far

This is the combined list of Linux commands used throughout the practicals, including their syntax, purpose and examples.

## **1. Basic Navigation Commands**

| No. | Command        | Use                                                                                 |
| --- | -------------- | ----------------------------------------------------------------------------------- |
| 1   | `pwd`          | Displays the current working directory.                                             |
| 2   | `ls`           | Lists files and directories in the current directory.                               |
| 3   | `ls -l`        | Displays files with detailed information such as permissions, owner, size and date. |
| 4   | `ls -a`        | Displays all files, including hidden files.                                         |
| 5   | `ls -al`       | Displays all files, including hidden files, with detailed information.              |
| 6   | `cd Documents` | Moves into the Documents directory.                                                 |
| 7   | `cd ..`        | Moves one directory level up.                                                       |
| 8   | `cd /etc`      | Moves directly to the `/etc` directory.                                             |
| 9   | `cd ~`         | Moves to the current user's home directory.                                         |

## **2. File Searching Commands**

| No. | Command                          | Use                                                       |
| --- | -------------------------------- | --------------------------------------------------------- |
| 10  | `find`                           | Searches for files and directories.                       |
| 11  | `find ~ -name mission_brief.txt` | Searches for mission_brief.txt inside the home directory. |
| 12  | `find ~ -name day1_report.txt`   | Searches for day1_report.txt inside the home directory.   |

**General syntax:**

```
find <starting_point> -name <filename>
```

**Examples:**

```
find ~ -name mission_brief.txt
find ~ -name day1_report.txt
```

- `find` = Search utility.
- `~` = Home directory.
- `-name` = Search using the filename.

## **3. File Reading Commands**

| No. | Command                                                          | Use                                                         |
| --- | ---------------------------------------------------------------- | ----------------------------------------------------------- |
| 13  | `cat`                                                            | Displays the contents of a file.                            |
| 14  | `cat mission_brief.txt`                                          | Reads mission_brief.txt from the current directory.         |
| 15  | `cat /home/ubuntu/Documents/.research/archive/mission_brief.txt` | Reads mission_brief.txt using its complete path.            |
| 16  | `cat os-release`                                                 | Displays Linux distribution information when inside `/etc`. |
| 17  | `cat /home/ubuntu/.logs/archive/day1_report.txt`                 | Reads day1_report.txt using its complete path.              |

**General syntax:**

```
cat <filename>
```

## **4. System Information Commands**

| No. | Command    | Use                                                                              |
| --- | ---------- | -------------------------------------------------------------------------------- |
| 18  | `whoami`   | Displays the currently logged-in username.                                       |
| 19  | `uname`    | Displays the kernel name.                                                        |
| 20  | `uname -a` | Displays complete system information, including kernel version and architecture. |


## **5. Disk Space Commands**

| No. | Command | Use                                                 |
| --- | ------- | --------------------------------------------------- |
| 21  | `df -h` | Displays disk space usage in human-readable format. |

Important output columns:

- `Filesystem` – Storage device or filesystem.
- `Size` – Total storage space.
- `Used` – Occupied storage space.
- `Avail` – Available storage space.
- `Use%` – Percentage of storage used.
- `Mounted on` – Location where the filesystem is mounted.

## **6. Important Linux Symbols and Shortcuts**

| Symbol                             | Meaning                                 |
| ---------------------------------- | --------------------------------------- |
| `~`                                | Home directory                          |
| `.`                                | Current directory                       |
| `..`                               | Parent directory                        |
| `/`                                | Root directory                          |
| `.` at the beginning of a filename | Indicates a hidden file or directory    |
| `Ctrl + C`                         | Interrupts or stops the running command |
