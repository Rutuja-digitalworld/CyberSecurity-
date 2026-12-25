# **Task 1 – What Is Offensive Security?**
<img width="552" height="407" alt="image" src="https://github.com/user-attachments/assets/818b3dd2-5f6a-41ed-b285-939d0083e2ed" />

## **1. What is Offensive Security?**

**Offensive Security** focuses on proactively testing computer systems, networks and applications by attempting to break into them to identify security weaknesses before real attackers can exploit them.

It helps organizations discover vulnerabilities and fix them to improve system security.

## **2. What is Ethical Hacking?**
<img width="865" height="543" alt="image" src="https://github.com/user-attachments/assets/d32c162c-6a58-42e7-a074-6359f9201e05" />

In this room, hacking refers to **Penetration Testing**.

Penetration testing is an ethical, legal and structured process of testing systems to identify security weaknesses so they can be fixed.

An ethical hacker uses hacking techniques to improve security, not to cause harm.

## **3. Questions Asked in Offensive Security**

An ethical hacker starts by asking questions such as:

- What is exposed?
- What can be accessed?
- What assumptions does the system make?

They then observe how systems respond to unexpected inputs to identify weaknesses.

## **4. Learning Objectives**

- Understand offensive security and its importance.
- Learn common offensive security terminology and methodology.
- Practice ethical hacking in a safe, permission-based environment.
- Identify further learning paths in cybersecurity.

## **Remember**

**Offensive Security = Testing systems like an attacker to find weaknesses before real attackers exploit them.**

**Penetration Testing = Ethical and authorized hacking to improve security.**

---------------------------------

# **Task 2 – Finding Weaknesses**

## **1. Core Offensive Security Terms**

| Term                | Description                                                                                                                 |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Red Teaming         | An authorized attack simulation that tests an organization's security defenses and identifies vulnerabilities.              |
| Penetration Testing | A structured security assessment where an authorized tester identifies and exploits vulnerabilities within a defined scope. |
| Vulnerability       | A weakness or flaw in a system, application or configuration that an attacker could exploit.                                |
| Exploit             | A technique used to take advantage of a vulnerability to achieve a specific result.                                         |
| Scope               | Defines which systems, applications and actions are allowed or not allowed during a security assessment.                    |

**Important:** Ethical hacking requires explicit permission. Testing must be performed only within the defined scope.

## **2. Practical – Finding Hidden Web Pages**

**Scenario:** Mike wants to launch his online shopping website. Before launching, he wants to identify hidden pages that might expose sensitive information.

**Target Website:**

```plaintext
http://www.onlineshop.thm/
```

### **Step 1. Manual Page Discovery**

Open the website using the **View Site** button.

Try adding the following page names at the end of the URL:

| Page     | URL                                  |
| -------- | ------------------------------------ |
| sitemap  | `http://www.onlineshop.thm/sitemap`  |
| mail     | `http://www.onlineshop.thm/mail`     |
| register | `http://www.onlineshop.thm/register` |
| login    | `http://www.onlineshop.thm/login`    |
| admin    | `http://www.onlineshop.thm/admin`    |

- If a page exists, the website displays its content.
- If a page does not exist, it returns **Error 404 (Not Found)**.

## **3. Automated Directory Discovery – Gobuster**

Manually checking URLs is time-consuming when there are many possible pages.

**Gobuster** is a command-line tool used to discover hidden directories and files on a web server.

### **Command**

```bash
gobuster dir --url http://www.onlineshop.thm/ -w /usr/share/wordlists/dirbuster/directory-list.txt
```

### **Command Breakdown**

| Command                                             | Purpose                                                |
| --------------------------------------------------- | ------------------------------------------------------ |
| `gobuster`                                          | Runs the Gobuster tool.                                |
| `dir`                                               | Specifies directory and file enumeration mode.         |
| `--url`                                             | Specifies the target website.                          |
| `http://www.onlineshop.thm/`                        | Target website URL.                                    |
| `-w`                                                | Specifies the wordlist to use.                         |
| `/usr/share/wordlists/dirbuster/directory-list.txt` | Wordlist containing possible directory and file names. |

### **What is a Wordlist?**

A **Wordlist** is a collection of possible words or names that a tool uses to discover hidden directories and files.

Gobuster tries these names against the target website and displays the paths it discovers.

**Remember:** Manual discovery checks URLs one by one, while Gobuster automates the process using a wordlist.

----------------------

## **Practical: Finding Hidden Web Pages Using Gobuster**


### **Steps Performed**

1. Opened the website: `http://www.onlineshop.thm/`.
2. Tested `/sitemap` manually. It returned **Error 404 – Not Found**.
3. Opened the terminal and executed:

```bash
gobuster dir --url http://www.onlineshop.thm/ -w /usr/share/wordlists/dirbuster/directory-list.txt
```

4. Gobuster scanned the website using the provided wordlist.
5. The scan discovered the hidden page:

```plaintext
/login (Status: 200)
```
<img width="910" height="872" alt="Screenshot 2026-12-25 005726" src="https://github.com/user-attachments/assets/474d2f98-a94d-4253-9951-831d4a5e765e" />

### **Observed Output**

| Result            | Value                        |
| ----------------- | ---------------------------- |
| Hidden web page   | `/login`                     |
| HTTP Status Code  | `200`                        |
| Meaning of 200    | OK – Page found successfully |
| `/sitemap` status | `404 – Not Found`            |

---------------------------

# **Task 3 – Exploiting Weaknesses**

## **1. What is Exploiting Weaknesses?**

**Exploiting Weaknesses** means taking advantage of vulnerabilities in a system to gain unauthorized access or perform actions that should not be allowed.

A single weakness may seem harmless, but combining multiple weaknesses can cause serious security problems.

**Example:**

1. Discovering a hidden login page (`/login`).
2. Finding that the login uses a weak password.
3. Using the credentials to access the application.

This is called **Chaining Weaknesses**.

## **2. Think Like a Hacker**

Ethical hackers think like attackers to identify weaknesses before malicious hackers exploit them.

Important points:

- **Ask Questions:** Don't assume everything works correctly.
- **Test the Unexpected:** Try inputs and actions developers may not have considered.
- **Chain Small Weaknesses:** Combine multiple weaknesses to identify bigger risks.
- **Think Like an Adversary:** Consider how an attacker might approach the target.

## **3. What Can Attackers Access?**

If attackers obtain valid login credentials, they may gain access to:

| Target                       | Description                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------- |
| Sensitive Functionality      | Modify data, view restricted content or trigger protected processes.            |
| User Data                    | Access personal information such as names, email addresses and account details. |
| Administrative Features      | Manage users, change settings or control the application.                       |
| Further Attack Opportunities | Discover additional vulnerabilities and expand access.                          |

## **4. Practical – Finding Login Credentials**

**Objective:** Find valid login credentials for the hidden login page discovered in Task 2.

Target login page:

```plaintext
http://www.onlineshop.thm/login
```

Known username:

```plaintext
admin
```

### **Step 1. Try Common Passwords**

Manually test the following passwords with username `admin`:

1. `abc123`
2. `123456`
3. `password`
4. `qwerty`
5. `654321`

One of these passwords will successfully log in and display the flag.

## **5. Automated Password Testing – Hydra**

**Hydra** is a password-testing tool that automates login attempts using a predefined password list.

This technique is called a **Dictionary Attack**.

A dictionary attack tries passwords from a wordlist until valid credentials are found.

### **Command**

```bash
hydra -l admin -P passlist.txt www.onlineshop.thm http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect" -V
```

### **Command Breakdown**

| Command              | Purpose                                                        |
| -------------------- | -------------------------------------------------------------- |
| `hydra`              | Runs the Hydra tool.                                           |
| `-l admin`           | Specifies the username as `admin`.                             |
| `-P passlist.txt`    | Specifies the password wordlist.                               |
| `www.onlineshop.thm` | Specifies the target website.                                  |
| `http-post-form`     | Specifies that the login uses an HTTP POST form.               |
| `/login`             | Login page path.                                               |
| `username=^USER^`    | Replaces `^USER^` with the username being tested.              |
| `password=^PASS^`    | Replaces `^PASS^` with the password being tested.              |
| `F=incorrect`        | Identifies a failed login using the response text `incorrect`. |
| `-V`                 | Enables verbose output to display each login attempt.          |

## **6. Practical Result**

- Hydra automatically tests passwords from `passlist.txt`.
- It identifies valid credentials when the login attempt succeeds.
- According to the task, the valid password appears on the **second-to-last line** of the results.
- Use the discovered credentials to log in and retrieve the flag.

<img width="1887" height="481" alt="Screenshot 2026-12-25 105004" src="https://github.com/user-attachments/assets/fd08359b-54c7-42da-a47b-c18473ae1fa0" />
<img width="845" height="505" alt="Screenshot 2026-12-25 105248" src="https://github.com/user-attachments/assets/8d47d936-4e7b-4b9a-a960-d1372a15a492" />
<img width="1260" height="385" alt="image" src="https://github.com/user-attachments/assets/16104b87-658f-4a52-9c59-8e79d7fab048" />
