# **🔗 Task 5: Piping, Filtering, and Sorting Data**

## **1. Piping (**`|`**) – Connect Commands**

**Purpose:** Piping allows the output of one command to become the input of another command.

**Symbol:** `|`

**Explanation:**

- The pipe symbol `|` connects multiple commands.
- The first command produces output.
- The next command receives that output as input and processes it.
- PowerShell piping passes **objects**, not just plain text. These objects contain data, properties, and methods.

**Example:**

<img width="1171" height="343" alt="image" src="https://github.com/user-attachments/assets/be8f424a-d416-413a-83e4-122fe7755068" />

**Explanation:**

- `Get-ChildItem` retrieves files and directories.
- `|` passes the retrieved objects to the next command.
- `Sort-Object Length` sorts them according to their size.
- By default, sorting is in ascending order (smallest to largest).

## **2.&#x20;**`Sort-Object`**&#x20;– Sort Data**

**Purpose:** Sorts objects based on a specified property.

**Syntax:**

```powershell
Sort-Object PropertyName
```

**Example:**

```powershell
Get-ChildItem | Sort-Object Length
```

**Explanation:**

- `Get-ChildItem` retrieves the files and directories.
- `Sort-Object` sorts the retrieved objects.
- `Length` is the property used for sorting the file sizes.
- By default, the output is arranged from smallest to largest.

To sort in descending order (largest to smallest):

```powershell
Get-ChildItem | Sort-Object Length -Descending
```

## **3.&#x20;**`Where-Object`**&#x20;– Filter Data**

**Purpose:** Filters objects based on specified conditions and returns only the objects that match those conditions.

**Syntax:**

```powershell
Where-Object -Property "PropertyName" -Operator "Value"
```

**Example:**
<img width="1156" height="308" alt="image" src="https://github.com/user-attachments/assets/91fbd629-5e33-401c-956f-ef19c67e0f0f" />


**Explanation:**

- `Get-ChildItem` retrieves files and directories.
- `Where-Object` filters the retrieved objects.
- `Extension` specifies the property to check.
- `-eq` checks whether the extension is equal to `.txt`.
- Only files with the `.txt` extension are displayed.

### **Comparison Operators**

These operators are used with `Where-Object` to filter objects based on conditions.

| Operator | Meaning                  | Explanation                                                  |
| -------- | ------------------------ | ------------------------------------------------------------ |
| `-eq`    | Equal to                 | Matches values that are equal.                               |
| `-ne`    | Not equal to             | Matches values that are different.                           |
| `-gt`    | Greater than             | Matches values greater than the specified value.             |
| `-ge`    | Greater than or equal to | Matches values greater than or equal to the specified value. |
| `-lt`    | Less than                | Matches values smaller than the specified value.             |
| `-le`    | Less than or equal to    | Matches values smaller than or equal to the specified value. |
| `-like`  | Matches a pattern        | Matches values according to a specified wildcard pattern.    |

**Example using&#x20;**`-like`**:**

<img width="1152" height="243" alt="image" src="https://github.com/user-attachments/assets/9747a7d0-b4a3-4847-b7e7-b44d43ca1484" />

**Explanation:**

- `Name` specifies the property being checked.
- `-like` matches a specified pattern.
- `ship*` matches names beginning with `ship`.
- `*` represents any characters that may follow.
- Only matching items, such as `ship-flag.txt`, are displayed.

## **4.&#x20;**`Select-Object`**&#x20;– Select Specific Properties**

**Purpose:** Selects specific properties from objects or limits the number of objects returned.

**Syntax:**

```powershell
Select-Object Property1,Property2
```

**Example:**

<img width="1152" height="285" alt="image" src="https://github.com/user-attachments/assets/9e88eda8-c943-496d-8057-309cd95aade8" />

**Explanation:**

- `Get-ChildItem` retrieves files and directories.
- `Select-Object` selects the properties we want to display.
- `Name` displays the file or directory name.
- `Length` displays the file size in bytes.
- Other properties are excluded from the displayed output.

## **5. Finding the Largest File Using Piping**

**Purpose:** Combines multiple cmdlets to identify the largest file in a directory.

**Command:**

<img width="866" height="236" alt="image" src="https://github.com/user-attachments/assets/a1eb34b9-b273-4fdc-8a70-2bbc9277474e" />

**Explanation (step by step):**

1. `Get-ChildItem` – Retrieves all files and directories in the current location.
2. `Sort-Object Length -Descending` – Sorts the objects by size, from largest to smallest.
3. `Select-Object -First 1` – Selects only the first object from the sorted results.

**Output:**

```plaintext
ship-flag.txt    2116
```

**Reason:** Since the objects are sorted in descending order, the largest file appears first. `-First 1` selects that file.

## **6.&#x20;**`Select-String`**&#x20;– Search Text Inside Files**

**Purpose:** Searches for a specific word or text pattern inside files.

**Syntax:**

```powershell
Select-String -Path "filename" -Pattern "text"
```

**Example:**

<img width="1163" height="145" alt="image" src="https://github.com/user-attachments/assets/fe572e62-8e6e-45e6-8fd5-03db9a620b09" />


**Explanation:**

- `Select-String` searches for text inside a file.
- `-Path` specifies the file to search.
- `-Pattern` specifies the word or text to find.
- It displays matching lines along with the filename and line number.

This means:

- `captain-hat.txt` – Name of the file.
- `8` – Line number where the match was found.
- `Don't touch my hat!` – Matching line.

**Additional information:** `Select-String` also supports Regular Expressions (Regex), which allow more advanced text-pattern searches.

**Equivalent commands:**

- Unix/Linux: `grep`
- Windows CMD: `findstr`

 ⚡ Quick Revision
| Cmdlet / Symbol | Purpose |
|---|---|
| | | Passes output from one command to another |
| Sort-Object | Sorts objects by a property |
| Where-Object | Filters objects based on conditions |
| Select-Object | Selects specific properties or limits results |
| Select-String | Searches for text patterns inside files |

<img width="1185" height="136" alt="image" src="https://github.com/user-attachments/assets/b180bf9a-6243-4240-98c6-fed086314aca" />

## **Step-by-step Explanation**

1. `Get-ChildItem` – Retrieves all files and directories from the current directory.
2. `|`**&#x20;(Pipe Operator)** – Passes the retrieved items to the next command.
3. `Where-Object` – Filters items based on a specified condition.
4. `-Property Length` – Specifies the file size property to check.
5. `-gt 100` – Displays only items whose size is greater than 100 bytes.
--------------------------

# **🖥️ Task 6: System and Network Information**

PowerShell provides cmdlets to retrieve detailed information about the computer, user accounts, and network configuration.

## **1.&#x20;**`Get-ComputerInfo`**&#x20;– System Information**

**Purpose:** Retrieves comprehensive information about the computer's system configuration.

**Command:**

```powershell
Get-ComputerInfo
```
<img width="1143" height="312" alt="image" src="https://github.com/user-attachments/assets/f95deebc-dd0f-404c-8638-7e0d75bc10c5" />


**Explanation:**

- Displays operating system details, hardware specifications, BIOS information, Windows version, and more.
- Provides an overall snapshot of the computer.

**Equivalent command:** `systeminfo`

## **2.&#x20;**`Get-LocalUser`**&#x20;– Local User Accounts**

**Purpose:** Lists all local user accounts configured on the system.

**Command:**

```powershell
Get-LocalUser
```
<img width="1147" height="287" alt="image" src="https://github.com/user-attachments/assets/a543c994-ad8e-4625-b69a-0d824c2f285b" />


**Explanation:**

- Displays local usernames, account status, and descriptions.
- `Enabled` indicates whether an account is active (`True`) or disabled (`False`).
- Helps administrators understand user accounts and system security.

## **3.&#x20;**`Get-NetIPConfiguration`**&#x20;– Network Configuration**

**Purpose:** Retrieves detailed network configuration information.

**Command:**

```powershell
Get-NetIPConfiguration
```
<img width="1085" height="312" alt="image" src="https://github.com/user-attachments/assets/d32b867a-30ab-40b9-91b3-5ebe55232f56" />

**Explanation:**

- Displays network interface details.
- Shows IP addresses, DNS servers, and default gateway configurations.
- Helps understand how the computer is connected to a network.

**Equivalent command:** `ipconfig`

## **4.&#x20;**`Get-NetIPAddress`**&#x20;– IP Address Information**

**Purpose:** Displays all IP addresses configured on the system.

**Command:**

```powershell
Get-NetIPAddress
```
<img width="1150" height="882" alt="image" src="https://github.com/user-attachments/assets/20e8fb4a-6cbd-48da-b39a-3dea20db7a4d" />

**Explanation:**

- Displays IPv4 and IPv6 addresses assigned to network interfaces.
- Shows interface names, address types, and prefix lengths.
- Can also display addresses that are not currently active.

## **⚡ Quick Revision**

| Cmdlet                   | Purpose                                                  |
| ------------------------ | -------------------------------------------------------- |
| `Get-ComputerInfo`       | Retrieves complete system information.                   |
| `Get-LocalUser`          | Lists local user accounts.                               |
| `Get-NetIPConfiguration` | Displays network configuration, DNS and gateway details. |
| `Get-NetIPAddress`       | Displays configured IPv4 and IPv6 addresses.             |

---------------------

# HANDS ON PRACTICAL 

## **Steps to Find the Enabled User**

The question asks you to find another **enabled user account** on the Windows lab machine, excluding your current user and the default `Administrator` account.

### **Step 1: Open PowerShell**

Connect to the Windows lab machine and open PowerShell.

### **Step 2: List Local User Accounts**

Run:

```powershell
Get-LocalUser
```
<img width="1443" height="290" alt="Screenshot 2026-12-27 215428" src="https://github.com/user-attachments/assets/d27e2d24-88c5-4294-83f8-2de029777491" />

This displays the local user accounts on the machine.

### **Step 3: Check the Enabled Column**

Look at the output:

```plaintext
Name          Enabled
----          -------
Administrator True
p1r4t3        True
```

- `Administrator` – Default administrator account.
- Your current username – Exclude this account.
- `p1r4t3` – Another enabled user account.

### **Step 4: Submit the Answer**

<img width="1172" height="147" alt="image" src="https://github.com/user-attachments/assets/ec23ce1c-1927-446c-ad92-5ff2717b3a6c" />

**Why?** The `Enabled` column shows `True`, meaning the `p1r4t3` account is enabled on the lab machine.

------------

<img width="1203" height="103" alt="image" src="https://github.com/user-attachments/assets/e74d0a57-3796-4562-83db-2bde065311ce" />

<img width="840" height="515" alt="Screenshot 2026-12-27 232825" src="https://github.com/user-attachments/assets/537a43c5-418c-4ade-9193-7aac406d4a0b" />

-------------------------
# **Steps to Find the Hidden Treasure 🏴‍☠️**

<img width="852" height="745" alt="image" src="https://github.com/user-attachments/assets/2fdd7241-dd47-4ed3-8552-b97a4579b345" />

### **Step 1: Navigate to the pirate's home folder**

```powershell
cd C:\Users\p1r4t3
```

### **Step 2: Display the folder contents**

```powershell
Get-ChildItem -Force
```

**Observation:** The output shows the `hidden-treasure-chest` folder.


### **Step 3: Enter the hidden treasure folder**

<img width="831" height="665" alt="image" src="https://github.com/user-attachments/assets/891ca333-5d12-4148-a2f9-e8348a73fda6" />


```powershell
cd .\hidden-treasure-chest
```

### **Step 4: Display its contents**

```powershell
Get-ChildItem -Force
```

**Observation:** The output shows the file `big-treasure.txt`.

### **Step 5: Read the treasure file**

```powershell
Get-Content .\big-treasure.txt
```

**Observation:** The file displays the flag:

```plaintext
THM{p34r1nAsh3ll}
```

<img width="1222" height="130" alt="image" src="https://github.com/user-attachments/assets/501ce518-ded4-4124-99bd-0a525f069b3d" />

-----------------------

# **Task 7: Real-Time System Analysis 🔍**

## **1. Get Running Processes**

- `Get-Process` displays all currently running processes.
- Provides details such as **CPU usage, memory usage and Process ID (PID)**.
- Useful for monitoring and troubleshooting running processes.

<img width="811" height="310" alt="image" src="https://github.com/user-attachments/assets/438389a7-5000-45e5-b3fb-dbbb4334d5aa" />

## **2. Get Services**

- `Get-Service` retrieves information about services on the machine.
- Shows the status of services, such as:
  - **Running** – Service is currently running.
  - **Stopped** – Service is not running.
  - **Paused** – Service is temporarily paused.
- Useful for troubleshooting and identifying suspicious services.
<img width="1100" height="337" alt="image" src="https://github.com/user-attachments/assets/3255b7ff-80ed-44d2-b5bb-421108d610a1" />


## **3. Get Network Connections**

- `Get-NetTCPConnection` displays current TCP network connections.
- Provides information about local and remote endpoints.
- Useful during incident response and malware analysis to identify suspicious connections or potential backdoors.

<img width="1155" height="498" alt="image" src="https://github.com/user-attachments/assets/81356548-77f5-4b1b-b805-615d5e1bdbf6" />


Important output columns:

| Column          | Description                               |
| --------------- | ----------------------------------------- |
| `LocalAddress`  | Local IP address                          |
| `LocalPort`     | Local port number                         |
| `RemoteAddress` | Remote IP address                         |
| `RemotePort`    | Remote port number                        |
| `State`         | Current connection state                  |
| `OwningProcess` | Process ID (PID) that owns the connection |

## **4. Get File Hash**

- `Get-FileHash` generates a hash of a file.
- Useful for:
  - Verifying file integrity.
  - Detecting potential file tampering.
  - Malware analysis and threat hunting.

<img width="963" height="190" alt="image" src="https://github.com/user-attachments/assets/97b73701-0606-405b-973f-41667509928d" />

**Output includes:**

- `Algorithm` – Hashing algorithm used (SHA256 in the example).
- `Hash` – Generated hash value.
- `Path` – File location.

## **5. View Alternate Data Streams (ADS)**

- PowerShell can display **Alternate Data Streams (ADS)** attached to a file.
- ADS are additional data streams associated with files in the NTFS file system.

<img width="1155" height="592" alt="image" src="https://github.com/user-attachments/assets/fbb4a5c1-949d-4521-9d50-fee57bfb17b1" />

The output shows two streams:

1. `:$DATA` – Default data stream of every NTFS file. Contains normal file contents and is not an ADS.
2. `housinginfo` – An additional hidden Alternate Data Stream attached to the file.

It appears as:

```plaintext
house_log.txt:housinginfo
```

Note: The ADS example belongs to a different machine and will not be available in the attached VM.

## **Summary of PowerShell Cmdlets**

| Cmdlet                 | Purpose                                   |
| ---------------------- | ----------------------------------------- |
| `Get-Process`          | Displays running processes                |
| `Get-Service`          | Displays services and their status        |
| `Get-NetTCPConnection` | Displays active TCP connections           |
| `Get-FileHash`         | Generates file hashes                     |
| `Get-Item -Stream *`   | Displays file data streams, including ADS |

# HANDS ON PRACTICAL 
# 1
<img width="1233" height="160" alt="image" src="https://github.com/user-attachments/assets/8b386383-5b7b-48b6-b58e-63a84778cbcd" />

<img width="1637" height="155" alt="Screenshot 2026-12-27 234623" src="https://github.com/user-attachments/assets/7e3a7daf-6d05-4f8d-abb5-e2ebd3e20256" />

--------------------------

# 2
<img width="1142" height="100" alt="image" src="https://github.com/user-attachments/assets/4797b124-a686-4180-8e60-5345fbebf0aa" />

<img width="1522" height="672" alt="Screenshot 2026-12-27 235508" src="https://github.com/user-attachments/assets/eb6ae7ea-4e8b-40c1-b055-fa45b261cd89" />

### Why is the answer OwningProcess?

Because the OwningProcess property identifies the process ID associated with a particular TCP connection.

We can use that PID to investigate which process is responsible for the connection.

--------------------------
# 3
<img width="1202" height="187" alt="image" src="https://github.com/user-attachments/assets/4a44240f-06a5-4481-9e1c-cab405810621" />

<img width="1383" height="155" alt="Screenshot 2026-12-27 235417" src="https://github.com/user-attachments/assets/948bf28e-528a-43e7-82e2-a8a730fa1017" />

**Explanation**
- Get-Service – Retrieves all services on the machine.
- | – Passes the output to the next command.
- Where-Object – Filters the services based on a condition.
- $_.DisplayName – Checks the DisplayName property of each service.
- -eq – Checks whether the value exactly matches the given text.
- "A merry life and a short one." – The pirate's motto, which was added as the service's modified DisplayName.

-----------------------

# **Task 8: Scripting 💻**

## **What Is Scripting?**

- **Scripting** is the process of writing and executing a series of commands stored in a text file called a **script**.
- It is used to automate tasks that are generally performed manually in a shell like PowerShell.
- Each line in a script acts like a task in a computer's to-do list.

### **Benefits of Scripting**

- Saves time.
- Reduces the chance of errors.
- Automates complex or repetitive tasks.
- Helps manage systems and process data.

## **Importance of PowerShell Scripting in Cybersecurity**

### **🔵 Blue Team**

Incident responders, malware analysts and threat hunters use PowerShell scripts to:

- Automate log analysis.
- Detect anomalies.
- Extract Indicators of Compromise (IOCs).
- Reverse-engineer malicious code.
- Scan systems for signs of intrusion.

### **🔴 Red Team**

Penetration testers and ethical hackers use PowerShell scripts to:

- Automate system enumeration.
- Execute remote commands.
- Create obfuscated scripts to bypass defences.
- Simulate attacks and test system security.

### **🖥️ System Administrators**

System administrators use PowerShell scripts to:

- Automate integrity checks.
- Manage system configurations.
- Secure networks.
- Enforce security policies.
- Monitor system health.
- Respond automatically to security incidents.

## **Introducing&#x20;**`Invoke-Command`

- `Invoke-Command` is a PowerShell cmdlet used to execute commands on **local and remote computers**.
- It helps automate tasks and manage multiple remote machines.
- It is useful for system administrators, security engineers and penetration testers.

### **Viewing Invoke-Command Examples**
<img width="1152" height="622" alt="image" src="https://github.com/user-attachments/assets/0534504e-4392-4c1d-81d8-24abcc118310" />

**Explanation:** Displays examples of how to use the `Invoke-Command` cmdlet.

### **Example 1: Run a Script on a Remote Computer**

```powershell
Invoke-Command -FilePath c:\scripts\test.ps1 -ComputerName Server01
```

- `-FilePath` – Specifies the script located on the local computer.
- `-ComputerName` – Specifies the remote computer where the script will run.
- The results are returned to the local computer.

### **Example 2: Run a Command on a Remote Computer**

```powershell
Invoke-Command -ComputerName Server01 -Credential Domain01\User01 -ScriptBlock { Get-Culture }
```

- `-ComputerName` – Specifies the remote computer.
- `-Credential` – Specifies the account used to execute the command.
- `-ScriptBlock` – Specifies the command to execute on the remote computer.
- `{ Get-Culture }` – The command that retrieves culture information.

The second example demonstrates that we don't need to know how to script to benefit from the power of Invoke-Command. In fact, by appending the -ScriptBlock { ... } parameter to the cmdlet's syntax, we can execute any command (or sequence of commands) on the remote computer. The result would be the same as if we were typing the commands in a local PowerShell session on the remote computer itself.


**Note:** PowerShell requests the password and authentication method for the specified user, then executes the command on the remote computer and returns the result.

## **Key Difference Between the Two Examples**

| Example        | Purpose                                                          |
| -------------- | ---------------------------------------------------------------- |
| `-FilePath`    | Executes an existing script on a remote computer.                |
| `-ScriptBlock` | Executes a command or sequence of commands on a remote computer. |

<img width="1182" height="166" alt="image" src="https://github.com/user-attachments/assets/2ec54542-09c7-4b85-b5ec-5ea76386e603" />

Invoke-Command executes Get-Service on the remote computer RoyalFortune using -ComputerName to specify the target and -ScriptBlock to specify the command.

---------------------------
