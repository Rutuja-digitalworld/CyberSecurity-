# **Task 1: Introduction**

## **Extending our Linux Knowledge**

In Linux Fundamentals Part 2, we will extend the skills learned in Part 1.

This room covers:

- **Commands, Flags and Arguments:** Learn how to use flags and arguments to harness the full power of Linux commands.
- **Linux Filesystem:** Learn how to copy and move files and explore important system directories.
- **File Permissions:** Understand how access to files and folders is managed and how to check your permission level.

------------------

# **Task 2: Accessing Linux Remotely 🔐**

## **How Does Remote Access Work (SSH)?**

**SSH (Secure Shell)** is a protocol that allows two devices to communicate securely over a network.

- It encrypts the data sent between two devices so that others cannot read it while travelling across the network.
- The data is decrypted when it reaches the destination device.
- SSH provides a secure way to access and control another computer remotely.
<img width="797" height="288" alt="image" src="https://github.com/user-attachments/assets/172c7622-0300-4b30-8d38-37c8129920fe" />

### **💻 Why Do We Use SSH?**

- SSH allows us to **log in to computers remotely** and use them.
- It is commonly used with **Linux** because many Linux computers do not have a graphical desktop environment.
- In such cases, we use the **command line** to interact with the remote computer.
- We can access a remote Linux machine through SSH even when it is running in the background.
------------------

<img width="1051" height="375" alt="image" src="https://github.com/user-attachments/assets/aa1e74dd-6cae-4586-8a70-a319b0fecf9e" />

--------------------------

### **⌨️ SSH Command Syntax**

```bash
ssh username@IP_address
```
<img width="1010" height="722" alt="Screenshot 2026-12-26 231454" src="https://github.com/user-attachments/assets/01c9b730-faa1-4235-b09e-4a5f1bd8e4de" />

**Example:**

```bash
ssh user@10.10.10.10
```

Here:

- `ssh` – Starts a secure remote connection.
- `user` – Username of the remote computer.
- `10.10.10.10` – IP address of the remote computer.

After executing the command, enter the account password when prompted.
<img width="1566" height="352" alt="image" src="https://github.com/user-attachments/assets/0be6ec95-332e-4abc-a93f-004b1a063efe" />
<img width="1572" height="347" alt="image" src="https://github.com/user-attachments/assets/d8eed20e-7be4-445b-a1f3-f3cbd024eaee" />

--------------------------------------

# **Task 4: Extending Commands – Arguments 🐧**

## **What Are Arguments?**

- **Arguments** are extra options used with commands to change their behaviour.
- They are written using a hyphen (`-`) followed by an option (flag/switch).
- Example: `ping -c`
- By default, commands perform their basic function.

### **Example: Using&#x20;**`ls`

\- `ls` lists files and folders but does not show hidden ones.

<img width="985" height="186" alt="image" src="https://github.com/user-attachments/assets/3c8a535e-5177-4640-9e1b-eca4aba172ee" />

- Using `ls -a` displays hidden files and folders too.
- `-a` stands for `--all`.
- Files and folders starting with `.` are hidden.

<img width="998" height="180" alt="image" src="https://github.com/user-attachments/assets/61bbd1bc-efd7-4b59-ad02-7f2db8efc7bb" />

-------------------------
## **Using&#x20;**`--help`

- Many commands support the `--help` argument.
- It displays:
  - Available options for the command.
  - A brief description of each option.
  - Examples of how to use them.

<img width="1027" height="503" alt="image" src="https://github.com/user-attachments/assets/515f8e23-e59e-4689-929d-71d7c8771a73" />

-----------

## **Introducing the MAN(ual) Page 📖**

- **MAN pages** are a source of information on Linux machines.
- They provide documentation about the arguments available for a command.
- Use the `man` command followed by the command name.

### **Example:&#x20;**`man ls`

<img width="1302" height="685" alt="image" src="https://github.com/user-attachments/assets/b6c7fccb-ccd3-4c53-9fe5-dea12b354e71" />


This displays the manual page for the `ls` command, including its name, usage, description and available options.

**Navigation:**

- Use the **arrow keys** to scroll up and down.
- Press **Ctrl + C** to exit the MAN page.

## **Practical: Commands and Arguments**

1. Answer the first question.
<img width="847" height="390" alt="image" src="https://github.com/user-attachments/assets/c0760951-37fd-4fc7-8f64-c2559ad19d23" />

---------------------

2. Use `ls -a` to find hidden folders. Use the hidden folder's name to answer the second question.
<img width="871" height="97" alt="Screenshot 2026-12-26 231505" src="https://github.com/user-attachments/assets/7fc377a3-49f7-4548-bb8b-8bcca734bcc1" />
<img width="1772" height="245" alt="image" src="https://github.com/user-attachments/assets/c49e4abf-4add-4d44-b996-656db227bed3" />


3. Use `ls -lh` and observe how the output becomes more detailed.

-------------------------------
# **Task 5: Managing Files on Linux**

## **📁 Purpose**

In cybersecurity, we frequently interact with the Linux filesystem. These commands help us:

- Create files and folders.
- Move files and folders.
- Copy files and folders.
- Delete files and folders.

## **📝 Important Linux Commands**

| Command | Full Form      | Purpose                         |
| ------- | -------------- | ------------------------------- |
| `touch` | touch          | Create a file                   |
| `mkdir` | make directory | Create a folder                 |
| `cp`    | copy           | Copy a file or folder           |
| `mv`    | move           | Move or rename a file or folder |
| `rm`    | remove         | Remove a file or folder         |

**💡 Info:** We can provide full file paths instead of navigating folder by folder.

Example: `directory1/directory2/note`

## **📄 Creating Files and Folders**

### **1.&#x20;**`touch`**&#x20;– Create a File**

- Creates a new blank, empty file.
- Takes the filename as an argument.
- To add content, use `echo` or a text editor.

```bash
touch recipe
```

<img width="1546" height="182" alt="image" src="https://github.com/user-attachments/assets/c9795125-41cb-4fd5-a3b5-57a6b75c2e6e" />


### **2.&#x20;**`mkdir`**&#x20;– Create a Directory**

- Creates a new folder (directory).
- Takes the folder name as an argument.

```bash
mkdir mydirectory
```
<img width="1542" height="177" alt="image" src="https://github.com/user-attachments/assets/71766247-ac51-45b6-a31a-72694961c854" />


**💡 Info:**

- We can create multiple files or folders using one command.
- To create folders within folders:

```bash
mkdir Documents/Homework/Assignment1
```

## **🗑️ Removing Files and Folders**

### `rm`**&#x20;– Remove Files and Folders**

- `rm` removes files.
- To remove a directory, use the `-R` argument.

```bash
rm -R mydirectory
```
<img width="1547" height="170" alt="image" src="https://github.com/user-attachments/assets/b19faf84-5ab5-4a0f-8334-f2329d7f3c3a" />


## **📋 Copying and Moving Files & Folders**

### **1.&#x20;**`cp`**&#x20;– Copy Files**

- Takes two arguments:
  1. Name of the existing file.
  2. Name of the new file.
- Copies the entire contents of the existing file into a new file.
- The original file remains unchanged.

```bash
cp recipe recipe2
```
<img width="1538" height="175" alt="image" src="https://github.com/user-attachments/assets/4a59d106-884c-44c5-8605-76067da84aa9" />


### **2.&#x20;**`mv`**&#x20;– Move or Rename Files**

- Takes two arguments, like `cp`.
- Moves or renames the original file instead of creating a copy.
- Can move a file into another folder or rename a file/folder.

**Example: Rename a file**

```bash
mv recipe recipe2
```
<img width="1536" height="178" alt="image" src="https://github.com/user-attachments/assets/1d0ce0d7-450b-4ac0-8370-02375322d93b" />


## **🎯 Practical Exercise**

**Task:** Copy the file `note` into the `Documents` directory.

```bash
cp note Documents/
```
---------------------------------------
<img width="508" height="120" alt="Screenshot 2026-12-26 232027" src="https://github.com/user-attachments/assets/ce4dbfd3-ba39-4754-9504-7229305557af" />

----------------------------
<img width="1588" height="207" alt="image" src="https://github.com/user-attachments/assets/2975f579-9176-4349-a3c5-77d8697c83e6" />

**Explanation:**

- `cp` – Copy command.
- `note` – Existing file.
- `Documents/` – Destination directory.

The original `note` file remains in its original location, and a copy is created inside `Documents`.

------------------------------------------------------

<img width="1550" height="348" alt="image" src="https://github.com/user-attachments/assets/d363885a-0c44-4b3a-8408-dc35cfc127e6" />

-----------------------------
# **Task 6: Common Directories**

## **🌳 Linux Filesystem Structure**

Linux filesystem starts at `/`, which is known as the **root directory**.

The filesystem can be understood as a tree:

- 🌳 **Trunk:** `/` (root of the filesystem)
- 🌿 **Branches:** Directories such as `/etc`, `/var`, `/home`
- 🍃 **Leaves:** Files and further directories inside them.

**💡 Info:** The term *root* can refer to the top of the entire filesystem or the main directory of a particular project.

## **📂 Important Linux Directories**

<img width="1378" height="558" alt="image" src="https://github.com/user-attachments/assets/910f7ad7-55fd-4e9e-b097-f9bd4f7ffbd1" />

### **1.&#x20;**`/etc`**&#x20;– System Configuration Files**

- One of the most important root directories.
- Stores system and program files used by Linux.
- Contains configuration files.
- The `sudoers` file contains a list of users and groups permitted to run `sudo` or commands as the root user.

### **2.&#x20;**`/var`**&#x20;– Variable Data**

- Stores data that services and applications frequently read or write.
- Contains log files, databases and other data not tied to a specific user.
- Log files are stored in `/var/log`.

**Example:**
<img width="1542" height="145" alt="image" src="https://github.com/user-attachments/assets/0ab1e8c2-b93b-451f-8725-96a308402d0c" />


### **3.&#x20;**`/root`**&#x20;– Root User's Home Directory**

- The home directory of the `root` system user.
- It is different from the `/home` directory.
- The root user's home directory is `/root`, **not&#x20;**`/home/root`.

**💡 Info:** Although `root` is a user, its home directory is stored separately.

### **4.&#x20;**`/tmp`**&#x20;– Temporary Files**

- Short for **Temporary**.
- Stores data that is only needed temporarily or for a short period.
- Similar to computer memory, its contents are generally cleared when the computer restarts.
- Any user can store files in this directory.

**Example:**
<img width="1536" height="143" alt="image" src="https://github.com/user-attachments/assets/7b85d6c2-1a47-43f4-89e4-285a8fa2e229" />

## **📌 Quick Revision**

| Directory | Purpose                                |
| --------- | -------------------------------------- |
| `/`       | Root of the filesystem                 |
| `/etc`    | System and program configuration files |
| `/var`    | Variable data, logs and databases      |
| `/root`   | Home directory of the root user        |
| `/tmp`    | Temporary files                        |

<img width="1577" height="562" alt="image" src="https://github.com/user-attachments/assets/43b61171-67e4-43f0-adb0-0566260cd3fa" />

------------------------------

# **Task 7: Permissions – Users & Groups**

## **🔐 Linux File Permissions**

Linux uses permissions to control which users can access files and folders.

We can use the `ls -l` command to view detailed file information, including permissions.

### `ls -l`**&#x20;– List File Permissions**

<img width="1542" height="185" alt="image" src="https://github.com/user-attachments/assets/4538a8e9-3515-4671-9031-d04fd4456a0d" />

The first three columns contain important information about file permissions, ownership and access.

### **Types of Permissions**

Each file or folder has permissions that determine which actions are allowed.

| Permission    | Meaning                                       |
| ------------- | --------------------------------------------- |
| Read (`r`)    | Open or read the file                         |
| Write (`w`)   | Make changes to the file                      |
| Execute (`x`) | Run the file, such as a script or application |

## **👥 Difference Between Users & Groups**

- Every file has **one owner**.
- A group of users can also be assigned to a file.
- The group has its own set of permissions, separate from the owner's permissions.
- Group permissions can allow users to read a file without giving them full control.

**Example: School Computer System**
<img width="828" height="827" alt="image" src="https://github.com/user-attachments/assets/fbde8d68-2e4c-45fd-8d3c-f3a741b4d39a" />

- IT administrators need full access to install software and manage student accounts.
- Students should have limited accounts so they cannot access other students' files or grades.
- Administrators can switch to a higher-access account when required.

## **🔄 Switching Between Users**
<img width="936" height="418" alt="image" src="https://github.com/user-attachments/assets/b92eba56-2c23-4ac6-af1c-b47bdf557b09" />

### `su`**&#x20;– Switch User**

The `su` command allows us to switch from one user account to another.

To switch users, you generally need:

1. The username of the account.
2. The user's password (unless you have sufficient root privileges).

### `su -l`**&#x20;– Login as Another User**

- The `-l` switch starts a login shell for the new user.
- It makes the shell more similar to an actual login by that user.
- We inherit more properties and environment settings of the new user.

**💡 Info:** The `su` command also supports other arguments, such as running a command after switching users or specifying a shell. Refer to its MAN pages to explore further.

## **🎯 Practical Exercise**

### **Step 1: Switch to user2**

```bash
su -l user2
```

**Password:**

```plaintext
user2
```
<img width="407" height="143" alt="Screenshot 2026-12-26 232832" src="https://github.com/user-attachments/assets/1c364f73-2ec9-4e21-b686-3ab0993105f8" />

### **Step 2: Read the important file**

Once logged in as `user2`, display the contents of the file named `important`.

```bash
cat important
```
<img width="1561" height="513" alt="image" src="https://github.com/user-attachments/assets/8a8b367f-c2b7-4502-8a26-5f3f9f6d3a89" />
