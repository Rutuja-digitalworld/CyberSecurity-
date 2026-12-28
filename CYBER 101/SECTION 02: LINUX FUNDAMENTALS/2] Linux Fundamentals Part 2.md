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

## **Logging in to Your Remote Linux Computer**

To connect to a remote Linux computer using SSH, we need two things:

1. **IP Address:** The IP address of the remote computer we want to access.
2. **Login Credentials:** The username and password of an account on that remote computer.

<img width="1051" height="375" alt="image" src="https://github.com/user-attachments/assets/aa1e74dd-6cae-4586-8a70-a319b0fecf9e" />

### **⌨️ SSH Command Syntax**

```bash
ssh username@IP_address
```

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
