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

Correct answer

```plaintext
p1r4t3
```
<img width="1172" height="147" alt="image" src="https://github.com/user-attachments/assets/ec23ce1c-1927-446c-ad92-5ff2717b3a6c" />

**Why?** The `Enabled` column shows `True`, meaning the `p1r4t3` account is enabled on the lab machine.

------------

<img width="1203" height="103" alt="image" src="https://github.com/user-attachments/assets/e74d0a57-3796-4562-83db-2bde065311ce" />

<img width="840" height="515" alt="Screenshot 2026-12-27 232825" src="https://github.com/user-attachments/assets/537a43c5-418c-4ade-9193-7aac406d4a0b" />

-------------------------


<img width="1222" height="130" alt="image" src="https://github.com/user-attachments/assets/501ce518-ded4-4124-99bd-0a525f069b3d" />

-----------------------
