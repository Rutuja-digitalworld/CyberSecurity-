<img width="591" height="592" alt="image" src="https://github.com/user-attachments/assets/b0af1fb3-317e-4130-8301-aaa144f89145" />

------------------
# **Task 2: Deploy Your Linux Machine**

## **🖥️ Set Up Your Virtual Environment**

To complete this room, we need to set up our virtual environment by starting:

1. **AttackBox:** Used to interact with the lab machine. Not required if using your VPN.
2. **Lab Machine:** The Linux machine where we will perform the practical tasks.

## **🚀 Deploying Your Linux Machine**

1. Click the **Start Lab Machine** button.
2. Scroll to the top of the page.
3. Check the machine deployment information.
4. Note down the displayed **IP address**.

<img width="1522" height="321" alt="image" src="https://github.com/user-attachments/assets/12c002df-59c0-4631-9753-f5679b60943f" />

**💡 Info:** The IP address is used to connect to your Linux machine using **SSH (Secure Shell)**.

## **💻 Deploying the TryHackMe AttackBox**

1. Click the **Start AttackBox** button.
2. Wait for the AttackBox to deploy.
3. Access it directly through your browser.

<img width="1553" height="322" alt="image" src="https://github.com/user-attachments/assets/58d13b16-cccc-41a4-bbfb-fc0ca5df8867" />

### **What is AttackBox?**

- AttackBox is an Ubuntu Linux machine hosted online in the cloud.
- It can be accessed and controlled through a web browser.
- It provides the tools needed to interact with the deployed lab machine.

<img width="1097" height="232" alt="image" src="https://github.com/user-attachments/assets/052e3fc9-e217-44a9-8618-cbf267b26a7d" />

---------------

<img width="990" height="727" alt="Screenshot 2026-12-26 233727" src="https://github.com/user-attachments/assets/6db24a55-8ac9-4c92-8247-5506785d9a1e" />

------------------------------
# **Task 3: Terminal Text Editors**

## **📝 Introduction to Terminal Text Editors**

Previously, we used the `echo` command with pipe operators (`>` and `>>`) to store text in files.

However, this method is not efficient when working with files containing multiple lines of text.

**Terminal text editors** allow us to create, edit and manage text directly from the Linux terminal.

Two commonly used text editors are:

- `nano`
- `vim`

## **1. Nano**

### **Creating or Editing a File**

The `nano` command is used to create or edit a file.

<img width="1542" height="238" alt="image" src="https://github.com/user-attachments/assets/11394bd1-9ff8-49fb-8d91-a93647dbc98c" />

- Opens Nano in the terminal.
- If the file doesn't exist, Nano creates it when saved.
- If the file already exists, we can edit its contents.

### **Writing Text Using Nano**

Once Nano opens:

- Type text directly into the editor.
- Use the **Up** and **Down** arrow keys to navigate between lines.
- Press **Enter** to start a new line.
<img width="1558" height="396" alt="image" src="https://github.com/user-attachments/assets/30a56c2c-441b-4d81-ab4d-32eef4ae1588" />


### **Important Nano Features**

Nano provides several useful features:

- Searching for text.
- Copying and pasting.
- Jumping to a specific line number.
- Checking the current line number.

### **Nano Keyboard Shortcuts**

These features can be accessed using the `Ctrl` key and a corresponding letter.

| Shortcut   | Function              |
| ---------- | --------------------- |
| `Ctrl + O` | Save file (Write Out) |
| `Ctrl + X` | Exit Nano             |
| `Ctrl + W` | Search for text       |
| `Ctrl + K` | Cut text              |
| `Ctrl + U` | Paste text            |
| `Ctrl + G` | Open Help             |
| `Ctrl + C` | Show current position |
| `Ctrl + _` | Go to a specific line |

**💡 Info:** In Nano, the `^` symbol represents the `Ctrl` key.

## **2. VIM**

<img width="808" height="428" alt="image" src="https://github.com/user-attachments/assets/d4a422c8-de00-4156-bb37-cf79b0a9b2f9" />

VIM is a more advanced terminal text editor.

Although it takes longer to become familiar with, it offers several useful features.

### **Benefits of VIM**

1. **Customisable:** Keyboard shortcuts can be modified according to your preferences.
2. **Syntax Highlighting:** Highlights code syntax, making it easier to write and maintain code.
3. **Terminal Compatibility:** Works on terminals where Nano may not be installed.
4. **Learning Resources:** Many tutorials and cheat sheets are available online.

**📚 Additional Resource:** [VIM Cheat Sheet](https://vim.rtorr.com/?utm_source=chatgpt.com)

**TryHackMe Room:** [Learn VIM](https://tryhackme.com/room/toolboxvim?utm_source=chatgpt.com)

# HANDS ON PRACTICAL
Follow these steps on your TryHackMe Linux machine.

### **Step 1: Switch to tryhackme's home directory**

```bash
cd /home/tryhackme
```
<img width="593" height="57" alt="Screenshot 2026-12-26 233801" src="https://github.com/user-attachments/assets/5066b276-6f23-4263-9960-662f5ff2326d" />

------------------
### **Step 2: Open the task3 file using Nano**

```bash
nano task3
```
<img width="1917" height="807" alt="Screenshot 2026-12-26 233755" src="https://github.com/user-attachments/assets/0f5a3aeb-e0c2-4e4c-af7d-a0f121d32691" />

---------------------
### **Step 3: Find the flag**

- Nano will open the `task3` file.
- Read the text displayed inside the file.
- Look for the flag, usually in the format `THM{...}`.

### **Step 4: Exit Nano**

Press:

```plaintext
Ctrl + X
```


### **Step 5: Submit the flag**

Copy the exact flag displayed in the file and paste it into the TryHackMe answer box.

<img width="1605" height="143" alt="image" src="https://github.com/user-attachments/assets/a45da5b3-2288-406a-8035-c1ea2781611a" />
