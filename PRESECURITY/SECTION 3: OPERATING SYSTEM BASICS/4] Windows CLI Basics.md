# **TryHackMe – Windows Command Line (CMD)**

This room introduces you to the **Windows Command Prompt (CMD)**, where you'll learn to interact with Windows using text-based commands instead of a graphical interface (GUI).

## **1. Introduction**

### **What is Windows Command Line?**

The **Command Prompt (CMD)** is a text-based interface in Windows that allows users to communicate with the operating system by typing commands.

Instead of manually clicking folders, files and settings, you can perform these tasks by entering commands.

**Example:**

- GUI: Double-click a folder to open it.
- CMD: Type `cd Documents` to enter the Documents folder.

### **Why is it important in Cyber Security?**

Cybersecurity professionals use CMD to:

- Investigate suspicious files and folders.
- Check system information.
- Identify network configurations.
- Troubleshoot Windows systems.
- Collect information during security investigations.

### **Learning Objectives**

By completing this room, you will learn:

1. Use Windows Command Prompt.
2. Navigate folders using commands.
3. Search for files by name.
4. Read files through the terminal.
5. Gather basic system and network information.

## **2. Linux CLI vs Windows CMD**

| Linux   | Windows CMD        | Purpose                                   |
| ------- | ------------------ | ----------------------------------------- |
| `pwd`   | `cd`               | Display current directory                 |
| `ls`    | `dir`              | List files and folders                    |
| `cd`    | `cd`               | Change directory                          |
| `cat`   | `type`             | Display file contents                     |
| `clear` | `cls`              | Clear terminal                            |
| `find`  | `where` / `dir /s` | Locate files (different search behaviour) |

Note: These commands are not exact equivalents in every situation.

**Important:** CMD and PowerShell are different command-line environments. This room focuses on CMD.

Send me the next Task screenshot or text. I'll explain it step by step and maintain concise, practical notes without skipping commands or outputs.

# **Task 2 – Windows CLI: Navigating Files and Finding Your First File**

## **1. Understanding the task**

In this task, we learn how to navigate through the Windows filesystem, list directories, search for files and read their contents using CMD.

The objective is to find a file named `task_brief.txt` somewhere inside the Administrator user folder.

## **2. Commands explained with your practical output**

## **Step 1: Check Current Directory –&#x20;**`cd`
<img width="765" height="215" alt="image" src="https://github.com/user-attachments/assets/40d5c715-3918-4c66-9f33-f6022f984e4c" />

```
cd
```

**Purpose:** Displays the current working directory (where you are currently located).

This means the terminal is currently inside the Administrator user folder.

## **Step 2: List Files and Folders –&#x20;**`dir`

<img width="517" height="561" alt="Screenshot 2026-12-21 122847" src="https://github.com/user-attachments/assets/4821d47c-6bda-4c1e-8435-96c93a9016eb" />

```
dir
```

**Purpose:** Displays all visible files and folders in the current directory.

Understanding the output:

| Output  | Meaning                      |
| ------- | ---------------------------- |
| `<DIR>` | Indicates a directory/folder |
| `.`     | Current directory            |
| `..`    | Parent directory             |
| Date    | Last modified date           |
| Time    | Last modified time           |
| File(s) | Number of files              |
| Dir(s)  | Number of directories        |

**Your output:** 0 files and 16 directories.

## **Step 3: Display Hidden Files –&#x20;**`dir /a`
<img width="1326" height="807" alt="Screenshot 2026-12-21 122859" src="https://github.com/user-attachments/assets/c52c477b-b7fe-477c-95a9-62cc93a1d5fb" />

```
dir /a
```

**Purpose:** Displays all files and directories, including hidden and system items.

To display only hidden items:

```
dir /a:h
```

- `/a` – Displays items with all attributes.
- `/a:h` – Displays only items marked as hidden.

## **Step 4: Navigate Between Folders –&#x20;**`cd`

**Enter a folder:**
<img width="778" height="227" alt="image" src="https://github.com/user-attachments/assets/921c288d-4016-4ea5-abf0-8c241ec838ec" />

```
cd Documents
```

Moves from the Administrator folder into Documents.

**Move one folder backward:**

```
cd ..
```

Moves to the parent directory.

Example:

```
C:\Users\Administrator\Documents
                 |
                 | cd ..
                 ↓
C:\Users\Administrator
```

### **Step 5: Search for a File –&#x20;**`dir /s`

```
dir /s task_brief.txt
```
<img width="1040" height="265" alt="image" src="https://github.com/user-attachments/assets/3795c75f-3c7d-48cc-ac19-1c963e80a1ea" />

**Purpose:** Searches for the specified file in the current directory and all its subdirectories.

Here:

- `dir` – Lists directory contents.
- `/s` – Searches through all subdirectories.
- `task_brief.txt` – Name of the file being searched.

## YOUR PRACTICAL OUTPUT
<img width="1580" height="117" alt="image" src="https://github.com/user-attachments/assets/930ab214-7734-4d11-8f4b-945c8c639188" />

The file was found at:

```
C:\Users\Administrator\Documents\Notes\research_yn6\exports_imv\screenshots\notes_wi6
```

### **Step 6: Open the File's Directory**
<img width="1167" height="50" alt="image" src="https://github.com/user-attachments/assets/0d3ea26a-72ed-43c1-8a2b-64b26c6c9a16" />

```
cd "C:\Users\Administrator\Documents\Notes\research_yn6\exports_imv\screenshots\notes_wi6"
```

**Purpose:** Moves directly into the folder containing the required file.

Why quotation marks?

They allow CMD to correctly handle paths containing spaces.

Now verify the file:

```
dir
```

The output should show `task_brief.txt`.

### **Step 7: Read the File –&#x20;**`type`
<img width="1092" height="225" alt="image" src="https://github.com/user-attachments/assets/eac8a2b6-70a9-4959-8c4c-e91d93713a4c" />

```
type task_brief.txt
```

**Purpose:** Displays the contents of a text file directly inside CMD.
<img width="1567" height="127" alt="image" src="https://github.com/user-attachments/assets/67217b28-dfa3-44ae-a05f-9d98f4825209" />

Task completed

--------------------------

# **Task 3 – Gathering System Information on Windows**

## **1. Overview**

In this task, we learn how to collect basic information about a Windows system using CMD.

Cybersecurity professionals perform system reconnaissance to understand the machine before troubleshooting issues or investigating security incidents.

The main things we need to identify are:

- Logged-in user account.
- Computer name.
- Windows operating system version.
- Network configuration.

## **2. Commands Explained**

### **Step 1: Identify the Logged-in User –&#x20;**`whoami`

```
whoami
```
<img width="251" height="72" alt="image" src="https://github.com/user-attachments/assets/8d913555-f7ae-4ba3-8951-55a16b532dc8" />

**Purpose:** Displays the username of the account currently logged into the system.

**Why is it important?**

- Identifies which user is accessing the machine.
- Helps understand the user's security permissions.
- Useful during security investigations to identify the account associated with an activity.

### **Step 2: Identify the Computer Name –&#x20;**`hostname`

```
hostname
```
<img width="285" height="57" alt="image" src="https://github.com/user-attachments/assets/499776bc-5118-4388-8783-88fe54976f17" />

**Purpose:** Displays the name assigned to the computer.

**Why is it important?**

- Helps uniquely identify a computer on a network.
- Useful for managing multiple systems.
- Helps analysts identify which machine is involved in an incident.

### **Step 3: Gather System Information –&#x20;**`systeminfo`

```
systeminfo
```
<img width="788" height="586" alt="image" src="https://github.com/user-attachments/assets/734d13f3-9e43-4612-ae2c-9e927684e366" />

**Purpose:** Displays detailed information about the Windows operating system and computer hardware.

**Important fields to understand:**

| Field               | Meaning                                          |
| ------------------- | ------------------------------------------------ |
| OS Name             | Name of the installed operating system           |
| OS Version          | Version and build number of Windows              |
| System Type         | Indicates whether the system is 32-bit or 64-bit |
| Host Name           | Name of the computer                             |
| System Manufacturer | Company that manufactured the computer           |
| System Model        | Model of the computer                            |

**Why is it important?**

Helps analysts understand the operating system, identify system specifications and check compatibility during troubleshooting or investigations.

### **Step 4: Check Network Configuration –&#x20;**`ipconfig`

```
ipconfig
```
<img width="817" height="701" alt="image" src="https://github.com/user-attachments/assets/8ab10fa5-c5e9-4384-8a64-38e2aaad6c08" />

**Purpose:** Displays the basic IP configuration of the computer.

**Important fields to understand:**

| Field           | Meaning                                                   |
| --------------- | --------------------------------------------------------- |
| IPv4 Address    | IP address assigned to the computer                       |
| Subnet Mask     | Identifies the network and host portions of an IP address |
| Default Gateway | Router address used to communicate with other networks    |

**Why is it important?**

- Identifies the machine's IP address.
- Helps understand how the computer connects to a network.
- Useful for network troubleshooting and security investigations.

<img width="1567" height="270" alt="image" src="https://github.com/user-attachments/assets/96fb9ad9-4a7e-4774-a303-c392d01cfeb9" />

## **3. All Commands – Quick Revision**

| Command                   | Purpose                               |
| --------------------------| ------------------------------------- |
| `whoami`                  | Identify the currently logged-in user |
| `hostname`                | Display the computer name             |
| `systeminfo`              | Display detailed system information   |
| `ipconfig`                | Display network configuration         |                                               
| ----------------------- | ---------------------------------------------------- |
| `cd`                    | Display current directory                            |
| `dir`                   | List files and folders                               |
| `dir /a`                | Display all items, including hidden and system items |
| `dir /a:h`              | Display only hidden items                            |
| `cd Documents`          | Enter Documents folder                               |
| `cd ..`                 | Move to parent directory                             |
| `dir /s task_brief.txt` | Search for a file in all subdirectories              |
| `cd "folder_path"`      | Navigate to a folder using its full path             |
| `type task_brief.txt`   | Read the contents of a text file                     |

--------------------


