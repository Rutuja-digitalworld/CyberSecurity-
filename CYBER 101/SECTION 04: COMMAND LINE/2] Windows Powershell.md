# **⚡ Windows PowerShell**

## **Task 1: Introduction**

### **What is PowerShell?**

- **PowerShell** is a command-line shell and scripting language developed for the Windows operating system.
- It allows users to interact with and manage Windows systems using commands.
- It can also be used to automate tasks and perform system administration.

### **Learning Objectives**

- Learn what PowerShell is and its capabilities.
- Understand the basic structure of PowerShell's language.
- Learn and execute basic PowerShell commands.
- Understand how PowerShell is used in the cybersecurity industry.

--------------------

# **⚡ Task 2: What Is PowerShell?**

## **What is PowerShell?**

- **PowerShell** is a cross-platform task automation solution developed by Microsoft.
- It combines three main components:
  1. **Command-line Shell** – Allows users to interact with the operating system using commands.
  2. **Scripting Language** – Allows users to write scripts to automate tasks.
  3. **Configuration Management Framework** – Helps manage and configure systems.
- It is built on the .NET framework.
- It supports Windows, macOS and Linux.
- Unlike traditional command-line tools, PowerShell is **object-oriented**, meaning it works with structured data instead of only plain text.

## **A Brief History of PowerShell**

- **Early 2000s:** Traditional Windows tools like `cmd.exe` and batch files had limitations in automating complex administrative tasks.
- **Jeffrey Snover:** A Microsoft engineer who developed the idea of an object-oriented command-line environment.
- **2006:** PowerShell was released to help administrators automate tasks and manage Windows systems more effectively.
- **2016:** Microsoft released PowerShell Core, an open-source and cross-platform version supporting Windows, macOS and Linux.

## **The Power in PowerShell**

### **What is an Object?**

- An **object** represents an item that contains data and functionality.
- It has two important components:

| Component  | Meaning                                        |
| ---------- | ---------------------------------------------- |
| Properties | Characteristics or information about an object |
| Methods    | Actions that an object can perform             |

**Example: Car Object**

| Properties | Methods    |
| ---------- | ---------- |
| Color      | Drive()    |
| Model      | HonkHorn() |
| FuelLevel  | Refuel()   |

### **Objects in PowerShell**

- Objects are the fundamental units in PowerShell.
- They contain information such as file names, usernames and file sizes.
- They also provide methods to perform actions, such as copying files or stopping processes.

### **What is a Cmdlet?**

- A **cmdlet** (pronounced command-let) is a built-in PowerShell command.
- Unlike traditional Command Shell commands that mainly process plain text, PowerShell cmdlets return **objects**.
- These objects retain their properties and methods, making data easier to access, filter and manipulate.

## **PowerShell vs Traditional Command Shell**

| Traditional Command Shell          | PowerShell                   |
| ---------------------------------- | ---------------------------- |
| Primarily works with plain text    | Works with objects           |
| Limited data manipulation          | Flexible data manipulation   |
| Uses traditional commands          | Uses cmdlets                 |
| Less suited for complex automation | Supports advanced automation |

<img width="1620" height="187" alt="image" src="https://github.com/user-attachments/assets/2d0bfbf3-e77b-49fc-9c7f-e82c162bf915" />

----------------
# TASK 3: POWERSHELL BASICS

Before continuing on our PowerShell journey, let’s connect to our lab environment. Press the Start Lab Machine button, then start the AttackBox by pressing the Start AttackBox button at the top of this page. The AttackBox machine will start in Split-Screen view. If it is not visible, use the blue Show Split View button at the top of the page.

You can follow the steps below to connect to the target VM via SSH using the Remmina client.

-----------------------
Click on Applications, marked with number 1 in the screenshot below. Select Internet (number 2), then Remmina (number 3).

<img width="737" height="668" alt="image" src="https://github.com/user-attachments/assets/4ec077f4-5ecb-415a-94ca-d2d7a9a79151" />

--------------------------
2.A popup window will appear, prompting you for a password to unlock the AttackBox's keyring. Click on Cancel to ignore the prompt.

<img width="746" height="217" alt="image" src="https://github.com/user-attachments/assets/5cae3657-24e8-4ad6-8ee2-9adc96522b8d" />

------------------------
3.Select the SSH option from the dropdown (number 1 in the screenshot below), then paste the target IP: MACHINE_IP in the bar at the top (number 2). Finally, click Enter.

<img width="743" height="555" alt="image" src="https://github.com/user-attachments/assets/cbcf498e-6acc-4b35-8f24-5ce5bb404255" />

---------------
<img width="1102" height="412" alt="image" src="https://github.com/user-attachments/assets/fea4c1d2-5050-4e03-9c9d-46b81534c968" />

-------------------------

# **⚡ Task 3: PowerShell Basics**

## **Launching PowerShell**

PowerShell can be launched in several ways on Windows:

- **Start Menu:** Search `powershell` and open Windows PowerShell or PowerShell.
- **Run Dialog:** Press `Win + R`, type `powershell` and press Enter.
- **File Explorer:** Type `powershell` in the address bar and press Enter.
- **Task Manager:** Open `File > Run new task`, type `powershell` and press Enter.
- **Command Prompt:** Type `powershell` and press Enter.

### **PowerShell Prompt**

After launching PowerShell, the prompt changes to:

<img width="1198" height="318" alt="image" src="https://github.com/user-attachments/assets/afe6fb48-8e60-4ed1-951e-f767569bcc90" />


- `PS` indicates that PowerShell is running.
- `C:\Users\captain` indicates the current working directory.

## **Basic Syntax: Verb-Noun**

PowerShell commands are called **cmdlets** (pronounced command-lets).

Cmdlets follow a standard `Verb-Noun` naming convention:

- **Verb:** Describes the action.
- **Noun:** Specifies the object on which the action is performed.

Examples:

| Cmdlet         | Purpose                                |
| -------------- | -------------------------------------- |
| `Get-Content`  | Retrieves and displays file content.   |
| `Set-Location` | Changes the current working directory. |

## **Basic Cmdlets**

### **1. Get-Command**

- Lists available cmdlets, functions, aliases and scripts in the current PowerShell session.
- Helps discover which commands can be executed.

<img width="1156" height="650" alt="image" src="https://github.com/user-attachments/assets/5211c1fa-0979-4dcf-9510-3f680825f452" />

<img width="1531" height="393" alt="image" src="https://github.com/user-attachments/assets/c806b241-f989-4f50-a862-6b3cd1e76c34" />


### **2. Get-Help**

- Provides detailed information about cmdlets.
- Displays usage, parameters and examples.

<img width="1157" height="888" alt="image" src="https://github.com/user-attachments/assets/d967dcea-983f-427b-95e4-fd2cbb7d81cf" />

Useful options:

| Command                       | Purpose                             |
| ----------------------------- | ----------------------------------- |
| `Get-Help Get-Date -examples` | Displays usage examples.            |
| `Get-Help Get-Date -detailed` | Displays detailed information.      |
| `Get-Help Get-Date -full`     | Displays complete help information. |
| `Get-Help Get-Date -online`   | Opens online documentation.         |

### **3. Get-Alias**

- PowerShell provides aliases, which are shortcuts or alternative names for cmdlets.
- Helps users familiar with traditional command-line tools.

<img width="1070" height="430" alt="image" src="https://github.com/user-attachments/assets/3fa279f0-51b3-4078-a24d-f0b4584ca433" />

Examples:

| Alias   | Actual Cmdlet   |
| ------- | --------------- |
| `dir`   | `Get-ChildItem` |
| `cd`    | `Set-Location`  |
| `cat`   | `Get-Content`   |
| `clear` | `Clear-Host`    |

## **Where to Find and Download Cmdlets**

PowerShell allows users to extend its functionality by downloading additional cmdlets from online repositories.

### **1. Find-Module**

- Searches for modules in online repositories such as the **PowerShell Gallery**.
- Modules are collections of cmdlets.

<img width="1160" height="320" alt="image" src="https://github.com/user-attachments/assets/3ffa9289-e3bf-42ec-950e-3e5247dd03f6" />


- `-Name` specifies the module name.
- `*` is a wildcard that helps search for names matching a pattern.

### **2. Install-Module**

- Downloads and installs modules from online repositories.
- Makes the cmdlets contained in those modules available for use.

<img width="1158" height="205" alt="image" src="https://github.com/user-attachments/assets/0f7e4c0c-47a9-490f-b55c-9a378b42c1fc" />

Note: `Find-Module` and `Install-Module` require an internet connection. The TryHackMe attached machine does not have internet access, so these commands will not work in that environment.

-------------------------
# 1

<img width="1177" height="147" alt="image" src="https://github.com/user-attachments/assets/a1c1c919-a162-4efc-a120-9b32081e3866" />

Reason:
- Get-Command retrieves a list of available PowerShell commands.
- -Name specifies that we want to search for commands by their names.
- Remove* searches for all commands whose names begin with Remove.
- The * is a wildcard, meaning it can match any characters after Remove.
Example: It can return commands like Remove-Item, Remove-Module, and Remove-Service.

Remember: The wildcard * helps find multiple commands with the same starting word.

--------------------------------
# 2

<img width="1220" height="98" alt="image" src="https://github.com/user-attachments/assets/3ca00ac3-24a6-4e91-9afc-93c2f199fdd6" />

Reason:
- In PowerShell, echo is an alias for the Write-Output cmdlet.
- An alias is an alternative name used to execute an existing command.
- Write-Output sends the specified data to the output stream, displaying it in the console by default.

--------------------------------
# 3

<img width="1218" height="106" alt="image" src="https://github.com/user-attachments/assets/77ff8c49-1a79-4b77-8d68-ac9409ea8866" />

Reason:
- Get-Help displays help information about a PowerShell cmdlet.
- New-LocalUser is the cmdlet whose usage we want to understand.
- -examples displays practical examples showing how to use that cmdlet.

Remember: Use Get-Help to understand a cmdlet, and add -examples when you specifically want example commands.

------------------------

# **📁 Task 4: Navigating the File System and Working with Files**

PowerShell provides cmdlets to navigate folders and manage files. These commands perform tasks similar to traditional Windows CMD commands.

## **1.&#x20;**`Get-ChildItem`**&#x20;– List Files and Directories**

**Purpose:** Displays all files and folders inside a specified location.

**Syntax:**

```powershell
Get-ChildItem -Path "path"
```

<img width="1147" height="440" alt="image" src="https://github.com/user-attachments/assets/ee1669a5-dc7f-42ce-86c0-f9a305008378" />

**Explanation:**

- `Get-ChildItem` lists files and directories.
- `-Path` specifies the location to explore.
- If no path is provided, it lists the contents of the current working directory.

**Equivalent commands:**

- PowerShell: `Get-ChildItem`
- Windows CMD: `dir`
- Linux: `ls`

## **2.&#x20;**`Set-Location`**&#x20;– Change Directory**

**Purpose:** Changes the current working directory to another location.

**Syntax:**

```powershell
Set-Location -Path "path"
```

<img width="1038" height="107" alt="image" src="https://github.com/user-attachments/assets/275ad193-e37d-4a16-a06e-87e22460e011" />


**Explanation:**

- `Set-Location` changes the current directory.
- `-Path` specifies the destination directory.
- `.\Documents` means the Documents folder inside the current directory.
- After execution, the PowerShell prompt shows the new location.

**Equivalent command:** `cd`

## **3.&#x20;**`New-Item`**&#x20;– Create Files and Directories**

**Purpose:** Creates a new file or directory using the same cmdlet.

**Syntax:**

```powershell
New-Item -Path "path" -ItemType "type"
```

**Example 1: Create a directory**

<img width="1155" height="223" alt="image" src="https://github.com/user-attachments/assets/ccf1d532-23d4-47cd-a716-9a4409fb57ec" />

**Example 2: Create a file**

<img width="1160" height="202" alt="image" src="https://github.com/user-attachments/assets/fb41c425-4b84-47f2-a533-ce2e685b7c32" />

**Explanation:**

- `New-Item` creates a new item.
- `-Path` specifies where the item should be created and its name.
- `-ItemType` specifies whether the item is a `Directory` or a `File`.

## **4.&#x20;**`Remove-Item`**&#x20;– Delete Files and Directories**

**Purpose:** Deletes files and directories.

**Syntax:**

```powershell
Remove-Item -Path "path"
```
<img width="1102" height="115" alt="image" src="https://github.com/user-attachments/assets/a9d9d694-2597-449e-b1d6-5e8a10298a56" />


To remove a directory:

```powershell
Remove-Item -Path ".\captain-cabin\captain-wardrobe"
```

**Explanation:**

- `Remove-Item` deletes the specified item.
- `-Path` identifies the file or directory to delete.
- The same cmdlet handles both files and directories.

**Equivalent commands:**

\- Windows CMD: `del` (files), `rmdir` (directories)

Be careful: Deleting an item can permanently remove its contents. Use `-Recurse` when you intentionally need to delete a directory and everything inside it.

## **5.&#x20;**`Copy-Item`**&#x20;– Copy Files and Directories**

**Purpose:** Creates a copy of a file or directory at another location.

<img width="1162" height="361" alt="image" src="https://github.com/user-attachments/assets/6d8a4d3f-5c34-4009-b4f2-28d1383da5e8" />


**Explanation:**

- `Copy-Item` copies the specified item.
- `-Path` specifies the original file or directory.
- `-Destination` specifies where the copy should be created.
- The original file remains unchanged.

**Equivalent command:** `copy`

## **6.&#x20;**`Move-Item`**&#x20;– Move Files and Directories**

**Purpose:** Moves a file or directory from one location to another.

**Syntax:**

```powershell
Move-Item -Path "source" -Destination "destination"
```

**Explanation:**

- `Move-Item` moves the specified item.
- `-Path` specifies the original location.
- `-Destination` specifies the new location.
- Unlike copying, the item is removed from its original location after being moved.

**Equivalent command:** `move`

## **7.&#x20;**`Get-Content`**&#x20;– Read File Contents**

**Purpose:** Reads and displays the contents of a file.

**Syntax:**

```powershell
Get-Content -Path "filename"
```

<img width="922" height="280" alt="image" src="https://github.com/user-attachments/assets/6235f292-3369-40b4-b7eb-9c9f6fbdd712" />

**Explanation:**

- `Get-Content` retrieves the contents of a file.
- `-Path` specifies the file to read.
- The file's contents are displayed in the PowerShell terminal.

**Equivalent commands:**

- Windows CMD: `type`
- Linux: `cat`

## **⚡ Quick Revision**

| PowerShell Cmdlet | Purpose                    | Traditional Equivalent  |
| ----------------- | -------------------------- | ----------------------- |
| `Get-ChildItem`   | List files and directories | `dir` / `ls`            |
| `Set-Location`    | Change directory           | `cd`                    |
| `New-Item`        | Create files/directories   | `mkdir` / file creation |
| `Remove-Item`     | Delete files/directories   | `del` / `rmdir`         |
| `Copy-Item`       | Copy files/directories     | `copy`                  |
| `Move-Item`       | Move files/directories     | `move`                  |
| `Get-Content`     | Read file contents         | `type` / `cat`          |

-----------------------
# TRY HACK ME ANSWERS 
## 1
<img width="1193" height="138" alt="image" src="https://github.com/user-attachments/assets/209b34ec-99a0-4e54-877b-89421733a07d" />

-----------------
## 2
<img width="1198" height="97" alt="image" src="https://github.com/user-attachments/assets/5f945f66-b9d6-41b0-b5ac-5126da07731a" />

-----------------------
## 3
<img width="1186" height="105" alt="image" src="https://github.com/user-attachments/assets/6d134558-c9d1-440c-b7c6-8c9c26198381" />

<img width="758" height="370" alt="Screenshot 2026-12-27 213538" src="https://github.com/user-attachments/assets/92cff7b3-b949-4c91-bb11-6e2bba040ef4" />

-----------------------------------
## HANDS ON PRACTICAL 
1] THE LOGIN CREDENTIAL :

<img width="825" height="477" alt="Screenshot 2026-12-27 213721" src="https://github.com/user-attachments/assets/e88e24b2-d953-4ebb-916b-bd69195b7d4c" />

2] LAUNCHING POWERSHELL 

<img width="805" height="625" alt="Screenshot 2026-12-27 213836" src="https://github.com/user-attachments/assets/409dcd57-4041-42f3-9f6f-67a6576271ff" />

3] LAUNCHED POWERSHELL BY THE COMMAND : powershell 

<img width="741" height="187" alt="Screenshot 2026-12-27 213850" src="https://github.com/user-attachments/assets/735fa618-857a-4ab7-8742-407b0e8c89c7" />

