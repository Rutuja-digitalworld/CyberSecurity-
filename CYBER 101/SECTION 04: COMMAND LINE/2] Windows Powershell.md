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
