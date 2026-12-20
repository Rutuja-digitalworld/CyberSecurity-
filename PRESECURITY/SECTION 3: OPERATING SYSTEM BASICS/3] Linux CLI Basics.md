## **Task 1 – Introduction**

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

## **Task 2 – Navigating the Linux Filesystem**

### **1. Introduction**

The Linux Terminal is a text-based interface used to control a Linux system by typing commands.

**Why do cybersecurity professionals use the Terminal?**

- Faster than using a graphical interface.
- Provides more control over the system.
- Many cybersecurity tools run through the terminal.

### **2. Basic Linux Navigation Commands**

**1.&#x20;**`pwd`**&#x20;– Print Working Directory**

Displays the current directory (location).

```
pwd
```

Example output:

```
/home/ubuntu
```

**2.&#x20;**`ls`**&#x20;– List Directory Contents**

Displays files and folders in the current directory.

```
ls
```

**3.&#x20;**`ls -l`**&#x20;– Detailed Listing**

Displays detailed information about files and directories, including:

- Permissions
- File size
- Owner and group
- Last modification date

```
ls -l
```

**4.&#x20;**`ls -al`**&#x20;– Show Hidden Files**

Displays all files, including hidden files.

```
ls -al
```

*Note:* Hidden files in Linux start with a dot (`.`) and are hidden by default.

**5.&#x20;**`cd`**&#x20;– Change Directory**

Used to move from one directory to another.

```
cd Documents
```

**6.&#x20;**`cd ..`**&#x20;– Move Back One Directory**

Moves one level up in the directory structure.

```
cd ..
```

### **3. Finding Files Using&#x20;**`find`

The `find` command searches for files and directories within a specified location.

**Syntax:**

```
find <starting_point> -name <filename>
```

Example:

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

### **4. Reading Files Using&#x20;**`cat`

The `cat` command displays the contents of a file in the terminal.

**Syntax:**

```
cat <filename>
```

Example:

```
cat mission_brief.txt
```

It displays the text written inside the file.



**Remember:** Before working with cybersecurity tools, it is important to understand how to navigate and interact with Linux using the command line.
