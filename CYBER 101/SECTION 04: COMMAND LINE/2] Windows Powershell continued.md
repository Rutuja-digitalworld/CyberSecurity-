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

```powershell
Get-ChildItem | Sort-Object Length -Descending | Select-Object -First 1
```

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

--------------------------

