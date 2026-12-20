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
## **Task 2 – Hands-on Practical**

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
