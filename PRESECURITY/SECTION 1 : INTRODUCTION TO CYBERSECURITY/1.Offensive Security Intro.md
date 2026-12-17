# TASK 1: THINK LIKE A HACKER
This task is about identifying the difference between **Offensive Security** and **Defensive Security**.

- **Offensive Security (Attacker's mindset):** Tries to find vulnerabilities in a system by testing how hackers could break in.
- **Defensive Security (Protective mindset):** Protects systems, monitors suspicious activities, and responds to cyberattacks.

**Simple example:**

- Person 1 tries to hack the bank's system to discover security weaknesses → Offensive Security.
- Person 2 monitors the bank's network, detects suspicious activity, and prevents attacks → Defensive Security.

<img width="908" height="721" alt="image" src="https://github.com/user-attachments/assets/8a9c3fba-3667-4040-a166-844bd6e8fb82" />

-------------------------------------

# TASK 2: FIND HIDDEN PAGES

### **1. What is a Hidden Page?**

- A hidden page is a webpage that is not directly linked on a website.
- Hackers search for hidden pages because they may contain sensitive information or admin functions.
- Examples: `/admin`, `/login`, `/bank-transfer`.

### **2. What is DIRB?**

- DIRB is a directory and file scanning tool.
- It is used to discover hidden directories and webpages on a website.
- It works by checking common words and names against a website.

### **3. Command Used**

```
dirb http://fakebank.thm
```

**Explanation:**

- `dirb` – Starts the directory scanning tool.
- `http://fakebank.thm` – Target website being scanned.

### **4. Scan Results**

| URL              | Description               |
| ---------------- | ------------------------- |
| `/images`        | Images directory          |
| `/bank-transfer` | Hidden bank transfer page |

### **5. Key Learning**

- Hidden pages can expose sensitive website functionality.
- DIRB helps security professionals discover these pages.
- Unlinked pages must also be protected with proper authentication and authorization.

**Remember:** Hiding a webpage does not make it secure.
<img width="1221" height="907" alt="image" src="https://github.com/user-attachments/assets/82aa2365-7410-45cc-afd8-c8f74e61e360" />

-----------------------------------------------

# TASK 3: ATTACK THE ADMIN PAGE 
## **Task 4: Attack the Admin Page**

### **1. Objective**

- Access the hidden bank-transfer page discovered in Task 3.
- Test whether the admin panel allows unauthorized money transfers.

### **2. Accessing the Admin Page**

<img width="772" height="662" alt="image" src="https://github.com/user-attachments/assets/170cb4b1-2511-4633-8869-38feebf0c5a9" />

Add `/bank-transfer` to the FakeBank website URL.

<img width="766" height="642" alt="image" src="https://github.com/user-attachments/assets/fb2df9ec-d71b-403f-a0db-d33ccd88d558" />

```
http://fakebank.thm/bank-transfer
```

### **3. Performing the Test**

1. Open the hidden bank-transfer page.
2. Select account number **8881**.
3. Enter a deposit amount of at least **2,000**.
4. Submit the transaction.
5. Check whether Mrs. G. Benjamin's account balance becomes positive.
6. A pop-up with green text will appear.

<img width="767" height="637" alt="image" src="https://github.com/user-attachments/assets/c11c5da6-5abd-4337-8eb9-5c98dbcfddcd" />
<img width="710" height="342" alt="image" src="https://github.com/user-attachments/assets/36e95792-b15c-4ed0-9b88-82939635a348" />

### **4. Question: How can FakeBank make this page secure?**

**Require login**

**Explanation:**

- Login authentication ensures only authorized users can access the admin panel.
- Making the URL harder to guess does not provide real security.
- Moving the page to another server does not prevent unauthorized access.

### **5. TryHackMe Answer**

```
BANK-HACKED
```
<img width="805" height="716" alt="image" src="https://github.com/user-attachments/assets/d3f3b4fa-438d-4da4-b805-82bd103cad58" />

### **6. Key Learning**

- Hidden pages are not automatically secure.
- Admin panels must require authentication.
- Access should be restricted to authorized users.
- Sensitive banking operations must have proper authorization checks.

