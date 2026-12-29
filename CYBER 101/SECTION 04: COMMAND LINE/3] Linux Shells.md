# **Linux Shells 🐧**

## **Task 1: Introduction to Linux Shells**

### **GUI vs CLI**

- **GUI (Graphical User Interface):** Allows users to interact with an operating system using graphical elements like buttons, icons and menus.
- **CLI (Command Line Interface):** Allows users to interact with an operating system by typing commands instead of using graphical elements.

### **What Is a Shell?**

- A **Shell** is a program that helps users interact with the operating system through the CLI.
- It provides features to execute commands and perform different operations.
- Using the CLI with a shell gives users more **power and control** over the system.
- It is generally more efficient and resource-friendly than performing operations through a GUI.

### **🍽️ Restaurant Analogy**

Think of a restaurant:

- **GUI:** Like ordering food from a menu. You select what you want, and the waiter serves it.
- **CLI:** Like going into the kitchen and preparing the food yourself.
- **Shell:** Acts like a cooking guide, providing instructions or suggestions to help you prepare the dish.

### **What Will This Room Cover?**

- Interacting with a Linux shell.
- Using basic shell commands.
- Exploring different types of Linux shells.
- Writing shell scripts.

## **Learning Objectives 🎯**

1. Learn how to interact with the Linux shell.
2. Use basic shell commands.
3. Explore the types of Linux shells available.
4. Write shell scripts.

<img width="1640" height="192" alt="image" src="https://github.com/user-attachments/assets/a2ec09cf-7829-4743-872f-0e4c2f979a5b" />

--------------------------------------

# **Task 2: How To Interact With a Shell? 🐧**

## **1. Set Up Your Virtual Environment**

To complete this room, start the **Lab Machine** by clicking the **Start Lab Machine** button.

- The machine opens in split-screen view.
- If the VM is not visible, click **Show Split View**.
- You can also connect through AttackBox or your own VPN-connected machine using SSH.

### **SSH Credentials**
<img width="576" height="350" alt="image" src="https://github.com/user-attachments/assets/0bc2bdf0-44d4-4906-8b31-6486f679af25" />


### **Shell Prompt**

Once the machine starts, the shell prompt will be ready to accept commands.

<img width="1008" height="113" alt="image" src="https://github.com/user-attachments/assets/f278b53b-45bf-4185-950e-a27072001f98" />


- Most Linux distributions use **Bash (Bourne Again Shell)** as their default shell.
- The default shell depends on the Linux distribution.

## **2. Basic Linux Shell Commands**

### **📍 Check Current Working Directory –&#x20;**`pwd`

- `pwd` stands for **Print Working Directory**.
- Displays the current directory you are working in.

<img width="1537" height="143" alt="image" src="https://github.com/user-attachments/assets/2c38cf2c-c41e-4024-a87f-c8a76a5c4989" />


### **📂 Change Directory –&#x20;**`cd`

- `cd` stands for **Change Directory**.
- Used to move from one directory to another.

<img width="1210" height="155" alt="image" src="https://github.com/user-attachments/assets/b3643c49-073b-482a-8da6-eba616fc82d5" />

### **📋 List Directory Contents –&#x20;**`ls`

\- `ls` displays the files and folders present in a directory.

<img width="1537" height="145" alt="image" src="https://github.com/user-attachments/assets/cf3ff4a6-0889-48dd-9a10-761afa595bd6" />

### **📄 Display File Contents –&#x20;**`cat`

\- `cat` displays the contents of a file.

<img width="1541" height="183" alt="image" src="https://github.com/user-attachments/assets/3b6ec966-1621-4273-867b-ee6a23d4402b" />


### **🔎 Search Inside a File –&#x20;**`grep`

- `grep` searches for a specific word or pattern inside a file.
- Useful for finding specific information in large text files.

<img width="1547" height="157" alt="image" src="https://github.com/user-attachments/assets/db5d90de-5512-4c65-bf9f-05047ac7c37e" />


## **Quick Command Reference**

| Command | Purpose                                      |
| ------- | -------------------------------------------- |
| `pwd`   | Shows current working directory              |
| `cd`    | Changes directory                            |
| `ls`    | Lists files and folders                      |
| `cat`   | Displays file contents                       |
| `grep`  | Searches for a word or pattern inside a file |

---------------------------------------
# **Task 3: Types of Linux Shells 🐧**

## **1. Check the Current Shell**

To check which shell you are currently using, execute:

<img width="1538" height="142" alt="image" src="https://github.com/user-attachments/assets/cdc564db-8004-4006-8f13-a4af59f67a71" />

- `$SHELL` displays the path of your current default shell.
- In this example, the shell is **Bash**.

## **2. List Available Shells**

- The file `/etc/shells` contains the list of installed shells available on a Linux system.
- Use the `cat` command to view them.

<img width="1537" height="515" alt="image" src="https://github.com/user-attachments/assets/12d0fc1c-fb46-4efd-b036-aed86e7e4b35" />

## **3. Switch Between Shells**

\- To switch shells, type the name of the shell installed on your system.

<img width="1545" height="155" alt="image" src="https://github.com/user-attachments/assets/effd98a8-6646-47f0-9c7d-d67a0d636afc" />

### **Permanently Change the Default Shell**

Use the `chsh` command:

```bash
chsh -s /usr/bin/zsh
```

- `chsh` – Changes the default login shell.
- `-s` – Specifies the new shell.
- `/usr/bin/zsh` – Path of the shell to be set as default.

## **4. Types of Linux Shells**

### **🐚 Bourne Again Shell (Bash)**

- Bash is the default shell for most Linux distributions.
- It is an enhanced replacement for older shells like `sh`, `ksh` and `csh`.
- It combines features from these older shells along with its own capabilities.

**Key Features:**

- Widely used shell with scripting capabilities.
- **Tab Completion:** Press `Tab` to automatically complete commands or get suggestions.
- **Command History:** Stores previously executed commands.
- Use the up and down arrow keys to access previous commands.
- Use `history` to display previously executed commands.

### **🐟 Friendly Interactive Shell (Fish)**

- Fish focuses more on user-friendliness.
- It is not the default shell in most Linux distributions.

**Key Features:**

- Simple syntax suitable for beginners.
- Automatic spelling correction for commands.
- Customizable command prompt with themes.
- Built-in syntax highlighting to improve readability and identify errors.
- Supports scripting, tab completion and command history.

### **⚡ Z Shell (Zsh)**

- Zsh is a modern shell that combines functionalities of previous shells.
- It is not installed by default in most Linux distributions.

**Key Features:**

- Advanced tab completion.
- Supports scripting.
- Automatic spelling correction.
- Extensive customization options.
- Supports command history and additional features.

## **5. Comparison of Linux Shells**
<img width="1212" height="705" alt="image" src="https://github.com/user-attachments/assets/61aff17d-7c44-44d4-9b17-dbf6d621a6d1" />

## **Conclusion**

Selecting the best Linux shell depends on your requirements and the features you need. Bash, Fish and Zsh are some of the different shells available in Linux, each offering its own capabilities.

<img width="1260" height="357" alt="image" src="https://github.com/user-attachments/assets/dcc2387e-a38c-4949-8b6c-460cd1b8b992" />

------------------------------

# **Task 4: Shell Scripting and Components 🐧**

## **1. What Is Shell Scripting?**

- A **Shell Script** is a file containing a set of commands that are executed together.
- Instead of entering multiple commands repeatedly, we can combine them into a script and execute the script whenever required.
- Scripting helps to **automate repetitive tasks** and saves time.
- Shell scripting can be performed using different programming languages, but this task focuses on scripting using a Linux shell.

## **2. Creating Your First Shell Script**

### **Step 1: Open the Terminal**

Select the Bash shell, which is widely used and is the default shell in most Linux distributions.

### **Step 2: Create a Script File**

Use the `nano` text editor to create a file with the `.sh` extension.

<img width="1230" height="95" alt="image" src="https://github.com/user-attachments/assets/656cd312-272a-4cd1-9928-a5ee5bb18210" />


\- `.sh` is the default file extension for Bash scripts.

### **Step 3: Add the Shebang**

Every script should start with a **Shebang (**`#!`**)**.

- Shebang is a combination of characters added at the beginning of a script.
- It specifies the interpreter that should be used to execute the script.

<img width="1233" height="95" alt="image" src="https://github.com/user-attachments/assets/79a5b898-5897-4610-8ada-280b929dcd32" />

Here, `/bin/bash` specifies Bash as the interpreter.

## **3. Variables**

- A **Variable** stores a value that can be reused in a script.
- Instead of repeatedly writing complex values like URLs or file paths, we can store them in variables and use their names whenever required.

### **Example: Taking User Input**

<img width="937" height="173" alt="image" src="https://github.com/user-attachments/assets/cdb9db32-092f-49b5-95b7-5a071b9703fe" />

**Explanation:**

- `#!/bin/bash` – Defines Bash as the interpreter.
- `echo` – Displays a message on the screen.
- `read name` – Takes input from the user and stores it in the variable `name`.
- `$name` – Accesses the value stored in the variable.
- The last `echo` displays a welcome message along with the user's name.

### **Save the Script**

Press the following keys:

1. `CTRL + X` – Exit the editor.
2. `Y` – Confirm saving.
3. `ENTER` – Confirm the filename.

### **Give Execution Permission**

Before executing the script, give it execution permission.

<img width="1240" height="93" alt="image" src="https://github.com/user-attachments/assets/7aa0243e-160f-464e-b6b6-a6addd548ada" />

### **Execute the Script**

<img width="1226" height="171" alt="image" src="https://github.com/user-attachments/assets/bf96426b-28f7-47c2-a9a5-30826298378e" />

**Why use&#x20;**`./`**?**

- `./` tells the shell to execute the script present in the current directory.
- Without `./`, the shell searches for the script in the directories listed in the `PATH` environment variable and may not find it.

## **4. Loops**

- A **Loop** is used to repeat a set of instructions multiple times.
- Instead of performing the same task individually, we can use a loop to automate it.

### **Example: Display Numbers from 1 to 10**

First, create a new file:

```bash
nano loop_script.sh
```

Add the following code:

<img width="912" height="187" alt="image" src="https://github.com/user-attachments/assets/e577290d-73b0-419b-977f-0bfff0500872" />


**Explanation:**

- `for i in {1..10}` – Iterates through numbers from 1 to 10.
- `i` – Variable that stores the current number in each iteration.
- `do` – Indicates the beginning of the loop code.
- `echo $i` – Displays the current value of the variable.
- `done` – Indicates the end of the loop.

### **Execute the Script**

Give execution permission:

```bash
chmod +x loop_script.sh
```

Run the script:

```bash
./loop_script.sh
```
<img width="1233" height="175" alt="image" src="https://github.com/user-attachments/assets/9286217d-2b18-49bf-8401-782b4f7bf01e" />


The script displays numbers from **1 to 10**.

## **5. Conditional Statements**

- **Conditional Statements** execute specific code only when a particular condition is satisfied.
- If the condition is not satisfied, another block of code can be executed.

### **Example: Check User Authorization**

Create a new file:

```bash
nano conditional_script.sh
```

Add the following code:

<img width="598" height="272" alt="image" src="https://github.com/user-attachments/assets/c61f8805-01fa-49ff-aea8-c979701bff14" />

**Explanation:**

- `echo` – Asks the user to enter their name.
- `read name` – Takes the user's input and stores it in the variable `name`.
- `if` – Starts the conditional statement.
- `[ "$name" = "Stewart" ]` – Checks whether the entered name matches `Stewart`.
- `then` – Executes the code when the condition is true.
- `else` – Executes the alternative code when the condition is false.
- `fi` – Marks the end of the conditional statement.

### **Output 1: Authorized User**
<img width="812" height="170" alt="image" src="https://github.com/user-attachments/assets/5a79d807-9e5b-460b-8101-954ba9984261" />

### **Output 2: Unauthorized User**

<img width="955" height="172" alt="image" src="https://github.com/user-attachments/assets/3cbf6600-fbf7-458d-a6fc-adab7c1b7b7e" />


## **6. Comments**

- **Comments** are sentences written inside code to explain its purpose and make it easier to understand.
- Comments do not affect the execution of a script.
- In Bash, comments start with the `#` symbol followed by a space.

### **Example: Script with Comments**

<img width="730" height="535" alt="image" src="https://github.com/user-attachments/assets/88021bf2-be69-45f6-b45b-ccfc1f8b7704" />


**Important Points:**

- Comments improve code readability and understanding.
- They are useful when revisiting code after some time or sharing it with others.
- Comments are best added to major and complex sections of a script.
- Multiple lines of comments can also be added.

<img width="1302" height="158" alt="image" src="https://github.com/user-attachments/assets/19ebac38-1388-4719-afbb-6e8c97a568f4" />

------------------------

<img width="1291" height="117" alt="image" src="https://github.com/user-attachments/assets/0257edb8-7875-4b79-848a-26cada279fca" />

------------------------------

<img width="1307" height="120" alt="image" src="https://github.com/user-attachments/assets/a1802920-ef3b-4600-bd01-2b3bc6efe98b" />

-----------------

# **Task 5: The Locker Script 🔐**

## **1. Requirement**

A user has a locker in a bank. A shell script is created to verify the user's identity before allowing access to the locker.

The script asks the user to enter three details:

| Detail       | Correct Value |
| ------------ | ------------- |
| Username     | `John`        |
| Company Name | `Tryhackme`   |
| PIN          | `7385`        |

- If all three details are correct, access is granted.
- If any detail is incorrect, access is denied.

## **2. Locker Script**

<img width="788" height="806" alt="image" src="https://github.com/user-attachments/assets/e16ccf94-3fbb-45c8-970f-dd965fd41677" />


## **3. Explanation of the Script**

### **A. Defining the Variables**

```bash
username=""
companyname=""
pin=""
```

- Three variables are created to store the user's username, company name and PIN.
- Initially, all variables are empty.

### **B. Defining the Loop**

```bash
for i in {1..3}; do
```

- The loop runs **3 times**, from 1 to 3.
- Each iteration asks the user for one detail.

### **C. Conditional Statements**

```bash
if [ "$i" -eq 1 ]; then
    echo "Enter your Username:"
    read username
elif [ "$i" -eq 2 ]; then
    echo "Enter your Company name:"
    read companyname
else
    echo "Enter your PIN:"
    read pin
fi
```

- `if` – Checks whether the loop value is 1.
- `-eq` – Checks whether two numbers are equal.
- `elif` – Checks whether the loop value is 2.
- `else` – Executes when neither previous condition matches.
- `read` – Takes input from the user.
- `fi` – Ends the conditional statement.

**How the loop works:**

| Iteration | Condition | Input requested |
| --------- | --------- | --------------- |
| 1         | `i = 1`   | Username        |
| 2         | `i = 2`   | Company name    |
| 3         | Otherwise | PIN             |

### **D. Checking Authentication**

```bash
if [ "$username" = "John" ] && [ "$companyname" = "Tryhackme" ] && [ "$pin" = "7385" ]; then
```

- Checks whether all three entered details match the correct values.
- `=` – Compares two strings.
- `&&` – Means AND; all three conditions must be true.
- `then` – Executes the success message if all conditions match.

### **E. Authentication Result**

```bash
echo "Authentication Successful. You can now access your locker, John."
```

Displays the success message when all details are correct.

```bash
else
    echo "Authentication Denied!!"
fi
```

If even one detail is incorrect, the script displays **Authentication Denied!!**.

## **4. Script Execution**
<img width="1008" height="307" alt="image" src="https://github.com/user-attachments/assets/73024b57-a404-4930-ae7e-bf842ca5a2c7" />


**Why was access denied?**

The entered PIN was `1349`, whereas the correct PIN is `7385`. Therefore, the authentication condition failed and access was denied.

<img width="1302" height="160" alt="image" src="https://github.com/user-attachments/assets/39df3bfd-6c9c-4030-b53c-e76fd9a77df0" />

-----------------------------

# **Task 6: Practical Exercise – Steps to Find the Flag 🔍**

<img width="533" height="382" alt="Screenshot 2026-12-28 005136" src="https://github.com/user-attachments/assets/63e28b39-06b8-4e20-8e59-78a8f8c5d9cb" />

### **Step 1: Become Root User**

```bash
sudo su
```

Enter the password: `user@Tryhackme`

### **Step 2: Go to the User Directory**

```bash
cd /home/user
```

Ye **Step 2 ke baad aur Step 3 se pehle** wala command hai. Iska purpose `/home/user` directory ke andar files dekhna hai.

```bash
ls -la
```

- `ls` – files aur folders list karta hai.
- `-l` – detailed information dikhata hai.
- `-a` – hidden files bhi dikhata hai.

Output mein `flag_hunt.sh` script dikh rahi hai.

<img width="857" height="322" alt="Screenshot 2026-12-28 011022" src="https://github.com/user-attachments/assets/4f34af09-af3e-4440-a517-3724d5a9ae8f" />

### **Step 3: Open the Script**

```bash
nano flag_hunt.sh
```

<img width="915" height="592" alt="Screenshot 2026-12-28 005357" src="https://github.com/user-attachments/assets/0257bbbb-4540-4654-ab62-b1eebaa9c2b6" />

### **Step 4: Make 3 Changes in the Script**

Initially, the script contains empty double quotes. Replace them as follows:

<img width="727" height="333" alt="image" src="https://github.com/user-attachments/assets/e52afe7a-839a-4dd6-aa69-f27032660ba6" />

**Change 1 – Set the directory**

```bash
directory="/var/log"
```

**Change 2 – Set the keyword**

```bash
flag="thm-flag01-script"
```

**Change 3 – Set the directory path in the for loop**

```bash
for file in "$directory"/*.log; do
```

Make sure there are no spaces inside the double quotes.

### **Step 5: Save the Script**

- Press `Ctrl + X`
- Press `Y`
- Press `Enter`

### **Step 6: Execute the Script**

```bash
bash flag_hunt.sh
```
<img width="722" height="92" alt="image" src="https://github.com/user-attachments/assets/b3f4e44d-70c6-46b9-9d22-701104c86431" />

### **Step 7: Check the Output**

The terminal displays:

```plaintext
Flag search in directory: /var/log in progress...
Flag found in: authentication.log
```

<img width="1315" height="152" alt="image" src="https://github.com/user-attachments/assets/e94f4f40-95a7-4166-bdb8-47eb2b28ce2a" />

### **Why is this the answer?**

The script searches all `.log` files inside `/var/log` using `grep -q` to check whether they contain the keyword `thm-flag01-script`. It prints the filename when a match is found. The matching file is **authentication.log**.

------------------------

# HANDSON PRACTICAL NUMBER 2
<img width="391" height="196" alt="Screenshot 2026-12-28 011038" src="https://github.com/user-attachments/assets/3b68500e-1b10-4ab6-8620-bbb84c3a726b" />

## **Steps to Find Where the Cat Is Sleeping 🐱**

### **Step 1: Become Root User**

```bash
sudo su
```

Enter the password: `user@Tryhackme`

### **Step 2: Search for the keyword&#x20;**`cat`

```bash
grep -Rin "cat" /home/user /var/log 2>/dev/null
```
<img width="920" height="430" alt="Screenshot 2026-12-28 011504" src="https://github.com/user-attachments/assets/2c439f6c-7a46-4d86-b3e4-81bf90ca382b" />

--------------------------------
 **Explanation of the Command**

This command searches for the word **cat** inside all files and subdirectories of `/home/user` and `/var/log`.

| Command       | Explanation                                                             |
| ------------- | ----------------------------------------------------------------------- |
| `grep`        | Searches for specific text or keywords in files.                        |
| `-R`          | Searches recursively inside directories and their subdirectories.       |
| `-i`          | Ignores case sensitivity (matches `cat`, `Cat`, `CAT`).                 |
| `-n`          | Displays the line number where the match is found.                      |
| `"cat"`       | The keyword being searched.                                             |
| `/home/user`  | First directory to search.                                              |
| `/var/log`    | Second directory to search.                                             |
| `2>/dev/null` | Redirects error messages to `/dev/null`, hiding them from the terminal. |

### **Step 3: Identify the Matching File**

Look for this output:

```plaintext
/var/log/authentication.log:1:the cat is sleeping under the tablI
```
<img width="915" height="143" alt="Screenshot 2026-12-28 011432" src="https://github.com/user-attachments/assets/bb269309-d4b4-43f3-89b8-a0104b5b79ca" />

### **Step 4: Understand the Output**

- `/var/log/authentication.log` – file containing the information.
- `1` – line number.
- `the cat is sleeping under the tablI` – matching text.

### **Step 5: Submit the Answer**

<img width="1303" height="126" alt="image" src="https://github.com/user-attachments/assets/f5575e80-4cfd-4bff-81c4-aa8bc0d00406" />

