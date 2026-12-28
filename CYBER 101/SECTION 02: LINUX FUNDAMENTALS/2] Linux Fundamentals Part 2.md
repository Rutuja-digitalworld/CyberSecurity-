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

![Uploading image.png…]()

3. Use `ls -lh` and observe how the output becomes more detailed.

-------------------------------
