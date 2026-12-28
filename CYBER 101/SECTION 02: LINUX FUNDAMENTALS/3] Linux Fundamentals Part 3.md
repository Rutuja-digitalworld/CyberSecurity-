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

---------------------------

# **Task 4: General / Useful Utilities**

## **📥 1. Downloading Files –&#x20;**`wget`

The `wget` command allows us to download files from the web using **HTTP (Hypertext Transfer Protocol)**.

- Used to download programs, scripts, images and other files.
- Requires the web address (URL) of the resource.

**Syntax:**
<img width="1562" height="160" alt="image" src="https://github.com/user-attachments/assets/49087278-1bba-4d2a-b333-f3feaeb5fafa" />

This downloads `myfile.txt` onto the current machine.

## **🔄 2. Transferring Files –&#x20;**`SCP (SSH)`

**SCP (Secure Copy Protocol)** allows us to securely transfer files between two computers using the **SSH (Secure Shell)** protocol.

Unlike the regular `cp` command, SCP transfers files between different systems using authentication and encryption.

### **Uses of SCP**

- Copy files and directories from the local system to a remote system.
- Copy files and directories from a remote system to the local system.

### **A. Local to Remote System**

**Example information:**

| Variable             | Value             |
| -------------------- | ----------------- |
| Remote IP address    | `192.168.1.30`    |
| Remote username      | `ubuntu`          |
| Local file           | `important.txt`   |
| Destination filename | `transferred.txt` |

**Command:**

```bash
scp important.txt ubuntu@192.168.1.30:/home/ubuntu/transferred.txt
```

This copies `important.txt` from the local machine to the remote machine and saves it as `transferred.txt`.

### **B. Remote to Local System**

**Example information:**

| Variable          | Value           |
| ----------------- | --------------- |
| Remote IP address | `192.168.1.30`  |
| Remote username   | `ubuntu`        |
| Remote file       | `documents.txt` |
| Local filename    | `notes.txt`     |

**Command:**

```bash
scp ubuntu@192.168.1.30:/home/ubuntu/documents.txt notes.txt
```

This copies `documents.txt` from the remote machine to the current local directory and saves it as `notes.txt`.

## **🌐 3. Serving Files – WEB**

Ubuntu machines come with Python3, which provides a lightweight module called **HTTPServer**.

It allows us to turn our computer into a temporary web server so that other computers can download files using commands such as `curl` and `wget`.

### **A. Starting a Python3 Web Server**

**Command:**

```bash
python3 -m http.server
```

- Starts a web server on port `8000` by default.
- Serves files from the directory where the command is executed.
- Other computers can access and download the available files.

<img width="882" height="860" alt="image" src="https://github.com/user-attachments/assets/87a2713e-2e34-4b0a-ada9-aac89d184755" />

Here, the web server is running from the `/webserver` directory on port `8000`.

### **B. Downloading Files from the Web Server**

To download a file, use `wget` with the machine's IP address, port number and filename.

**Syntax:**

<img width="1568" height="135" alt="image" src="https://github.com/user-attachments/assets/a6341637-eb71-4b99-8040-3920b181d4ac" />


**Example:**

<img width="1537" height="448" alt="image" src="https://github.com/user-attachments/assets/160e8fca-f73c-49e6-920a-e405b4171080" />

### **Important Points**

- Open a **new terminal** to run the `wget` command.
- Keep the terminal running the Python3 web server active.
- The server continues running until you cancel it.
- You must specify port `8000` in the download URL because that is the default port used by Python's HTTPServer.

### **Limitation of Python HTTPServer**

- It does not provide directory indexing in the way discussed in this task.
- You must know the exact filename and location of the file you want to download.

**Alternative: Updog**

[Updog – GitHub](https://github.com/sc0tfree/updog?utm_source=chatgpt.com)

Updog is a more advanced yet lightweight web server.

## **📌 Quick Revision**

| Command                  | Purpose                                   |
| ------------------------ | ----------------------------------------- |
| `wget`                   | Download files from the web               |
| `scp`                    | Securely transfer files between computers |
| `python3 -m http.server` | Start a lightweight Python web server     |
| `curl`                   | Access resources from a web server        |

# HANDS ON PRACTICAL 
Follow these steps to download and read the hidden flag file on your TryHackMe AttackBox.

### **Step 1: Start the Python web server**

On your **Lab Machine**, navigate to the directory containing `.flag.txt` and start the server:

```bash
python3 -m http.server
```

Keep this terminal running.

### **Step 2: Open a new terminal**

On your **TryHackMe AttackBox**, open a new terminal. Do not close the terminal running the Python server.

### **Step 3: Download the flag file**

Replace `MACHINE_IP` with your actual Lab Machine IP address.

```bash
wget http://MACHINE_IP:8000/.flag.txt
```

### **Step 4: Read the downloaded file**

Once downloaded successfully, execute:

```bash
cat .flag.txt
```

<img width="1507" height="895" alt="Screenshot 2026-12-26 234936" src="https://github.com/user-attachments/assets/f462053e-9fda-4e73-a27f-c812cdf4a175" />

### **Step 5: Submit your answer**

The terminal will display the contents of `.flag.txt`.

**Copy the exact contents** and paste them into the TryHackMe answer box.
<img width="1630" height="181" alt="image" src="https://github.com/user-attachments/assets/4adfa4b5-2258-4602-af64-62da970d3c25" />



Remember

&#x20;The filename starts with a dot (`.flag.txt`), so it is a hidden file in Linux.

-------------------------

# **Task 5: Processes 101**

## **⚙️ What are Processes?**

A **process** is a program that is currently running on a machine.

- Processes are managed by the **Kernel**.
- Every process has a unique ID called **PID (Process ID)**.
- PID is assigned when a process starts.

**Example:** The 60th process started may have PID 60.

## **👀 Viewing Processes**

### **1.&#x20;**`ps`**&#x20;– View Running Processes**

The `ps` command displays processes running in the current user's session.

It provides information such as:

- PID – Process ID.
- Status – Current process status.
- Session – Session running the process.
- CPU time – CPU usage time.
- Command – Program or command being executed.

**Example:**

```bash
ps
```
<img width="387" height="242" alt="image" src="https://github.com/user-attachments/assets/e4ac5b26-ce09-42a7-a9d9-729e3d215397" />


### **2.&#x20;**`ps aux`**&#x20;– View All Processes**

To view processes running under other users and system processes, use:

```bash
ps aux
```
<img width="815" height="192" alt="image" src="https://github.com/user-attachments/assets/e61aef6a-dc5e-4e3b-8fcb-33d658d28c68" />

- Displays processes from all users.
- Includes system processes that are not associated with a terminal session.
- Provides additional process information.

### **3.&#x20;**`top`**&#x20;– Real-Time Process Monitoring**

The `top` command displays real-time statistics about running processes.

- Shows continuously updated process information.
- Statistics refresh every 10 seconds by default.
- Arrow keys can be used to browse different process rows.

**Command:**

```bash
top
```
<img width="815" height="262" alt="image" src="https://github.com/user-attachments/assets/dfb67d1a-151f-496d-a00d-47d5731fef91" />


## **🛑 Managing Processes**

### `kill`**&#x20;– Terminate or Control Processes**

The `kill` command sends signals to a process using its PID.

**Syntax:**

```bash
kill PID
```

**Example:**

```bash
kill 1337
```

This sends a termination signal to the process with PID `1337`.

### **Important Process Signals**

| Signal    | Purpose                                                   |
| --------- | --------------------------------------------------------- |
| `SIGTERM` | Terminates a process but allows cleanup tasks beforehand. |
| `SIGKILL` | Immediately kills a process without cleanup.              |
| `SIGSTOP` | Stops or suspends a process.                              |

## **🔄 How Do Processes Start?**

### **1. Namespaces**

Namespaces are used by the operating system to isolate processes and separate the resources available to them.

- Help divide resources such as CPU, RAM and priority.
- Provide process isolation for security.
- Processes within the same namespace can see each other.

**💡 Analogy:** Think of namespaces as dividing a cake into slices. Each process gets access to its allocated resources.

### **2. systemd – Process Management**

- `systemd` is one of the first processes started during system boot on Ubuntu.
- It acts as the system's init system.
- It manages user processes and services.
- Programs started on the system run as child processes within the process hierarchy managed by systemd.

**Note:** PID 1 is normally assigned to `systemd` on modern Ubuntu systems.

<img width="1026" height="71" alt="image" src="https://github.com/user-attachments/assets/ff519040-90b8-4029-940a-4283f0792c0d" />

## **🚀 Starting Processes / Services on Boot**

Some applications, such as web servers, database servers and file transfer servers, need to start automatically when the system boots.

### `systemctl`**&#x20;– Manage Services**

The `systemctl` command allows us to interact with the `systemd` process/daemon.

**Syntax:**

```bash
systemctl [option] [service]
```

### **Important systemctl Options**

| Option    | Purpose                           |
| --------- | --------------------------------- |
| `start`   | Start a service                   |
| `stop`    | Stop a service                    |
| `enable`  | Enable a service to start on boot |
| `disable` | Disable automatic startup on boot |
| `status`  | Check the service status          |

**Examples:**

Start Apache:

```bash
systemctl start apache2
```

Stop Apache:

```bash
systemctl stop apache2
```

Check Apache status:

```bash
systemctl status apache2
```

Enable Apache at boot:

```bash
systemctl enable apache2
```

Disable Apache at boot:

```bash
systemctl disable apache2
```

## **⏯️ Backgrounding and Foregrounding Processes**

Processes can run in two states:

1. **Foreground:** Runs directly in the terminal, and the terminal is occupied by that process.
2. **Background:** Runs without occupying the terminal, allowing us to execute other commands.

### **1.&#x20;**`&`**&#x20;– Run a Process in the Background**

Adding `&` at the end of a command runs it in the background.

**Foreground example:**

<img width="482" height="180" alt="image" src="https://github.com/user-attachments/assets/46436ce8-561c-440d-85cf-77d2d025cf4b" />


**Background example:**

```bash
echo "Hi THM" &
```

- Runs the command in the background.
- The terminal displays the process/job information instead of waiting for normal foreground interaction.

**Use:** Useful for commands such as copying files or running scripts while continuing other tasks.

### **2.&#x20;**`Ctrl + Z`**&#x20;– Suspend a Foreground Process**
<img width="675" height="438" alt="image" src="https://github.com/user-attachments/assets/b9849157-cfa1-4db8-a38d-a228d287a1bb" />

- Pressing `Ctrl + Z` suspends the currently running foreground process.
- The process is paused and returned to the shell as a background job.
- It is an effective way to pause a running script or command.

## **🔙 Foregrounding a Process**

### `fg`**&#x20;– Bring a Background Process to the Foreground**

The `fg` command brings a background or suspended job back to the foreground.

**Command:**

<img width="387" height="112" alt="image" src="https://github.com/user-attachments/assets/4befda52-0726-46de-b3b5-9cbb4bd8fd95" />


- Brings the most recent background job to the foreground by default.
- Allows us to interact with the process again.
- Its output is returned to the terminal.

To check running processes and identify a process:

```bash
ps aux
```

## **📌 Quick Revision**

| Command / Shortcut | Purpose                                  |
| ------------------ | ---------------------------------------- |
| `ps`               | View current user's processes            |
| `ps aux`           | View processes from all users            |
| `top`              | Monitor processes in real time           |
| `kill PID`         | Send a signal to a process               |
| `systemctl`        | Manage system services                   |
| `&`                | Run a command in the background          |
| `Ctrl + Z`         | Suspend a foreground process             |
| `fg`               | Bring a background job to the foreground |

# HANDS ON PRACTICAL 
Follow these steps on your TryHackMe Linux machine.

### **Step 1: Connect to your deployed machine**

Open your AttackBox terminal and connect using SSH:

```bash
ssh tryhackme@MACHINE_IP
```
<img width="1010" height="722" alt="Screenshot 2026-12-26 231454" src="https://github.com/user-attachments/assets/5f4cdaba-e8e6-40f9-aacf-723dfbc48b54" />


Replace `MACHINE_IP` with your actual lab machine IP.

### **Step 2: List all running processes**

Run:

<img width="1211" height="765" alt="Screenshot 2026-12-27 000442" src="https://github.com/user-attachments/assets/432c0269-efa1-4b57-a5b1-8f222687e150" />

This displays processes running under all users, including system processes.

### **Step 3: Locate the suspicious process**

- Carefully examine the `COMMAND` column.
- Look for an unusual or unfamiliar process.
- Check the process name and command being executed.

### **Step 5: Find the flag**

Check the process command and its arguments in the output.

The flag should be visible in the process information, usually in this format:

```plaintext
THM{...}
```
<img width="1917" height="381" alt="Screenshot 2026-12-27 000502" src="https://github.com/user-attachments/assets/97168063-fe36-4e20-b6ce-1228a9122bb9" />

----------------------
**Alternative command:**

```bash
ps aux | grep -i flag
```

This can help search for processes containing the word `flag`, but it may not find the flag if it is embedded elsewhere in the command.

### **Step 6: Submit the flag**
<img width="1576" height="130" alt="image" src="https://github.com/user-attachments/assets/09105c00-4a8e-40fa-95ff-f129c426b18d" />

Copy the exact flag and paste it into the TryHackMe answer box.

---------------------------
## TRYHACKME QUESTION ANSWERS
# 1

<img width="1571" height="137" alt="image" src="https://github.com/user-attachments/assets/ef5d3e28-3393-4327-b49d-1a4977e2db55" />

**Reason:**

In Linux, every process is assigned a unique **PID (Process ID)** when it starts.

- Previous process ID = `300`
- The next process ID = `300 + 1`
- New process ID = **`301`**

Therefore, the new process will have PID **301**, assuming sequential assignment and no PID wraparound.

------------------
# 2
<img width="1582" height="122" alt="image" src="https://github.com/user-attachments/assets/b5604ee8-4a31-4d2d-9273-133d9e25ddff" />

---------------------------
# 3
<img width="1615" height="122" alt="image" src="https://github.com/user-attachments/assets/7b2e7b0e-37bf-4839-a18d-0f9ee50b7940" />

**Reason:** `systemctl stop` is used to stop a running service named `myservice`.

----------------------

# 4

<img width="1622" height="118" alt="image" src="https://github.com/user-attachments/assets/5b098cdb-fd0f-4595-ae8a-263c02ce0a21" />


**Reason:** `systemctl enable` configures the service to start automatically when the system boots up.

**Remember:**

- `start` → Starts the service now.
- `stop` → Stops the service now.
- `enable` → Starts the service automatically at boot.

----------------------------------
# 5

<img width="1587" height="130" alt="image" src="https://github.com/user-attachments/assets/3875f31e-5ae1-4840-bc3b-1c8e1fa0a461" />

-----------------

# **⏰ Task 6: Maintaining Your System – Automation**

## **What is Cron?**

<img width="782" height="536" alt="image" src="https://github.com/user-attachments/assets/f85c4f48-504a-4a1e-801a-1f673234fe4e" />

- **Cron** is a process used to schedule tasks to run automatically at specific times.
- It can execute commands, back up files, or launch programs automatically.
- **Crontab** is a special file that contains scheduled tasks (cron jobs).
- The `cron` process manages and executes these scheduled tasks.

## **Crontab Format**

A crontab entry requires **6 values**:

| Value | Description        |
| ----- | ------------------ |
| MIN   | Minute to execute  |
| HOUR  | Hour to execute    |
| DOM   | Day of the month   |
| MON   | Month of the year  |
| DOW   | Day of the week    |
| CMD   | Command to execute |

**Format:**

```bash
MIN HOUR DOM MON DOW CMD
```
<img width="676" height="367" alt="image" src="https://github.com/user-attachments/assets/2f264aba-373c-403a-b4d7-c251e22d1ab3" />


## **Understanding Wildcards (**`*`**)**

- `*` is a wildcard that means **every possible value** for that field.
- It is used when we don't want to restrict a particular time or date field.

## **Example: Backup Every 12 Hours**

<img width="635" height="452" alt="image" src="https://github.com/user-attachments/assets/f9b951b1-61a4-4a19-9125-493fe6e7992a" />

**Explanation:**

- `0` – At minute 0.
- `*/12` – Every 12 hours.
- `*` – Every day of the month.
- `*` – Every month.
- `*` – Every day of the week.
- `cp -R` – Copies the Documents folder recursively to `/var/backups/`.

## **Editing Crontab**

Use:

```bash
crontab -e
```

- Opens the crontab file for editing.
- You can select an editor, such as Nano, to add or modify scheduled tasks.

## **Useful Resources**

- [Crontab Generator](https://crontab-generator.org/?utm_source=chatgpt.com)
- [Cron Guru](https://crontab.guru/?utm_source=chatgpt.com)

---------------------------
# HANDS-ON PRACTICAL : **Steps to find when the crontab will run ⏰**

You need to connect to the deployed TryHackMe machine and inspect its scheduled cron jobs.

**Step 1: Connect to the machine**

Open the AttackBox terminal and enter:

```bash
ssh tryhackme@MACHINE_IP
```

Replace `MACHINE_IP` with your actual deployed machine IP.

**Step 2: Check the user's crontab**

```bash
crontab -l
```

<img width="868" height="687" alt="Screenshot 2026-12-27 001309" src="https://github.com/user-attachments/assets/4c373227-d60f-4904-91c1-a14fa3feb967" />

This lists cron jobs for the current user.

<img width="1625" height="130" alt="image" src="https://github.com/user-attachments/assets/5f71a47e-d736-49e2-bf31-dfde82d283e5" />

--------------------------------------

# **📦 Task 7: Maintaining Your System – Package Management**

## **Introducing Packages & Software Repositories**

- **Packages** are software applications or tools that can be installed on a Linux system.
- Developers submit their software to an **APT repository**.
- If approved, the software becomes available for users to install.
- Linux allows users to access open-source tools and software.
- **Repositories** are locations that store software packages.

<img width="1190" height="505" alt="image" src="https://github.com/user-attachments/assets/2c09a0b7-a2a2-48bb-a0c5-5fc567ae36af" />

## **What is APT?**

- `apt` stands for Advanced Package Tool.
- It is used to manage software packages on Ubuntu.
- It allows users to install, update and remove software.
- It also checks repositories for available software updates.

## **Managing Repositories**

Repositories can be added in two ways:

1. Using the `add-apt-repository` command.
2. Manually adding repository information to the APT sources list.

Additional community repositories allow users to install software that may not be available in the default Ubuntu repositories.

## **GPG Keys**

- **GPG (GNU Privacy Guard)** keys are used to verify the integrity and authenticity of downloaded software.
- They help ensure that the software comes from a trusted developer.
- If the key does not match the trusted key, the software will not be downloaded.

## **Adding a Repository (Sublime Text 3 Example)**

<img width="865" height="140" alt="image" src="https://github.com/user-attachments/assets/04a0cfb5-9ffc-4434-a052-eaeb77c31a95" />
<img width="780" height="132" alt="image" src="https://github.com/user-attachments/assets/74b6e962-a7a8-4060-82d2-d3be132201fd" />

**Step 1: Download and trust the GPG key**

```bash
wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
```

**Step 2: Create a repository file**

Create a file named `sublime-text.list` inside:

```bash
/etc/apt/sources.list.d/
```

**Step 3: Add repository information**

Open the file using Nano:

```bash
sudo nano /etc/apt/sources.list.d/sublime-text.list
```

Add the Sublime Text repository information and save the file.

**Step 4: Update APT**

```bash
sudo apt update
```

This makes APT recognise the newly added repository.

**Step 5: Install Sublime Text**

```bash
sudo apt install sublime-text
```

Note: TryHackMe deployed machines do not have internet access, so this example is for understanding the process.

## **Removing Repositories and Packages**

**Remove a repository using:**

```bash
sudo add-apt-repository --remove ppa:PPA_Name/ppa
```

Alternatively, manually delete the repository file that was added.

**Remove a software package using:**

```bash
sudo apt remove sublime-text
```

## **Important Commands**

| Command                       | Purpose                  |
| ----------------------------- | ------------------------ |
| `apt update`                  | Updates the package list |
| `apt install package-name`    | Installs a package       |
| `apt remove package-name`     | Removes a package        |
| `add-apt-repository`          | Adds a repository        |
| `add-apt-repository --remove` | Removes a repository     |

------------------------
# **📋 Task 8: Maintaining Your System – Logs**

## **What are Log Files?**

- Log files contain information about applications and services running on a Linux system.
- They are stored in the `/var/log` directory.
- They help administrators monitor system health, troubleshoot issues and investigate suspicious activities.

## **Log Rotation**

- Linux automatically manages log files through a process called **log rotation**.
- It prevents log files from growing indefinitely by managing older logs.

## **Common Service Logs**

The following services maintain their own logs:

- **Apache2:** Web server logs.
- **Fail2ban:** Monitors suspicious activities, such as attempted brute-force attacks.
- **UFW (Uncomplicated Firewall):** Firewall logs.

## **Types of Apache2 Logs**

Two important types of web server logs are:

### **1. Access Log**

- Records requests made to the web server.
- Helps administrators understand who accessed the server and what requests were made.

### **2. Error Log**

- Records errors encountered by the web server.
- Helps developers and administrators troubleshoot problems.

## **Operating System Logs**

Linux also maintains logs containing information about:

- How the operating system is running.
- Actions performed by users.
- Authentication attempts.

## **Important Directory**

```bash
/var/log
```

To view available log files:

```bash
ls /var/log
```

To read a log file:

```bash
cat /var/log/filename
```

<img width="915" height="657" alt="image" src="https://github.com/user-attachments/assets/1358331a-c0a3-4875-a3fe-7a580b849471" />

<img width="1056" height="272" alt="image" src="https://github.com/user-attachments/assets/4218e997-fcd2-44c3-ae50-65ec532ea038" />

------------------
# PRACTICAL HANDS ON 
<img width="1916" height="395" alt="Screenshot 2026-12-27 002553" src="https://github.com/user-attachments/assets/8f619f60-ef2f-4138-8a07-9059a4e512d5" />

<img width="1897" height="77" alt="Screenshot 2026-12-27 002632" src="https://github.com/user-attachments/assets/f93acdc4-2818-4c73-bf54-d8fe8ed9fc10" />

<img width="1627" height="262" alt="image" src="https://github.com/user-attachments/assets/cf6a045d-b42b-4454-9a2c-0f1e0502b3ee" />

----------
### WHY WE CHOSE THAT FILE 

```bash
ls -la /var/log/apache2/
```

It showed these files:

```plaintext
access.log
access.log.1
error.log
error.log.1
error.log.2.gz
other_vhosts_access.log
```

### **How to decide which file to open?**

**Step 1:** List all available log files.

```bash
ls -la /var/log/apache2/
```

**Step 2:** Open the access log first.

```bash
cat /var/log/apache2/access.log
```

**Step 3:** If the required entry is not there, check the rotated log:

```bash
cat /var/log/apache2/access.log.1
```

**Why&#x20;**`access.log.1`**?**

- `access.log` → Current access log.
- `access.log.1` → Older, rotated access log.
- `error.log` → Records server errors, not normal access requests.

In your case, the `catsanddogs.jpg` request was found in `access.log.1`, so we used that file.

Continue your learning in some other TryHackMe rooms that are dedicated to Linux tools or utilities:

----------------------------
Bash Scripting - https://tryhackme.com/room/bashscripting

Regular Expressions - https://tryhackme.com/room/catregex
