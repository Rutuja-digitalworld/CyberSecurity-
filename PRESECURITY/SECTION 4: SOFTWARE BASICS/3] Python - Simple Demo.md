# **Task 1: Introduction – Guess the Number Game**

### **Objective**

Create a Python game where the computer randomly selects a number and the user tries to guess it.

### **How the Game Works**

1. Computer secretly selects a number between **1 and 20**.
2. User enters a guess.
3. Computer checks the guess:
   - Too low → Guess a higher number.
   - Too high → Guess a lower number.
   - Correct → User wins!
4. Game continues until the correct number is guessed.

<img width="867" height="421" alt="image" src="https://github.com/user-attachments/assets/86231a12-9d4f-4ea2-91f3-e36b4bce7f6d" />

----------------------------------
## **Task 2: Variables**

### **1. Set Up Virtual Environment**

1. Click **Start Lab Machine**.
2. Wait for the virtual machine to load.
3. Visual Studio Code (VS Code) opens automatically.
4. Open the Python project to follow along.

### **2. Understanding Variables**

Variables are used to store data that can be accessed and modified during program execution.

Our game uses three main variables:

| Variable | Purpose                                         |
| -------- | ----------------------------------------------- |
| `secret` | Stores the computer's randomly selected number. |
| `guess`  | Stores the number entered by the user.          |
| `tries`  | Counts the number of guesses made.              |

### **3. Generating a Random Number**

Python provides the `random` module to generate random numbers.

**Code:**
<img width="912" height="261" alt="image" src="https://github.com/user-attachments/assets/bc10df27-b85e-47b8-aa8f-f64ddbffcc71" />

**Explanation:**

- `import random` – Imports the random module.
- `random.randint(1, 20)` – Generates a random integer between 1 and 20 (both included).
- `secret` – Stores the randomly generated number.
- `tries = 0` – Initializes the attempt counter.
- `guess = 0` – Initializes the guess with a value outside the valid range.
- `print()` – Displays a message on the screen.

### **4. Taking User Input**

The `input()` function accepts input from the user.

**Code:**
<img width="703" height="171" alt="image" src="https://github.com/user-attachments/assets/c153afd9-294a-433e-b879-ac5c044c2599" />


**Explanation:**

- `input()` – Takes input from the user as a string (text).
- `text` – Temporarily stores the entered value.
- `int(text)` – Converts the string into an integer.
- `guess` – Stores the converted number.
- `tries = tries + 1` – Increases the attempt counter by 1.

**Example:**

If the user enters `10`:

- `text = "10"` (String)
- `guess = 10` (Integer)
- `tries = 1`

### **5. Complete Code – guess_v1.py**

The incomplete program is saved at:
<img width="856" height="420" alt="image" src="https://github.com/user-attachments/assets/71554da9-deed-44c2-b0e5-bb78d0f2b073" />


### **6. Important Python Functions**

| Function               | Use                               |
| ---------------------- | --------------------------------- |
| `import`               | Imports a module.                 |
| `random.randint(a, b)` | Generates a random integer.       |
| `print()`              | Displays output.                  |
| `input()`              | Accepts user input.               |
| `int()`                | Converts a value into an integer. |

### **Important Concepts**

- **Variable:** Stores data in a program.
- **String:** A data type used to store text.
- **Integer:** A data type used to store whole numbers.
- **Random Number:** A number generated unpredictably within a specified range.
- **Counter:** A variable used to count occurrences or attempts.

Note: This is an incomplete version of the game. It accepts only one guess and does not yet compare the guess with the secret number. Conditional statements and loops will be introduced in the next task.
<img width="1585" height="332" alt="image" src="https://github.com/user-attachments/assets/c87094f5-e333-4ff4-9c3e-3e17537a8d6d" />

---------------------

## **Task 3: Conditional Statements**

### **1. What are Conditional Statements?**

- Conditional statements allow a program to make decisions based on conditions.
- They execute different blocks of code depending on whether a condition is `True` or `False`.
- Python uses `if`, `elif` and `else`.

### **2. Working of if, elif and else**

| Statement | Purpose                                                |
| --------- | ------------------------------------------------------ |
| `if`      | Checks the first condition.                            |
| `elif`    | Checks another condition if the previous one is false. |
| `else`    | Executes when all previous conditions are false.       |

### **3. Game Logic (Pseudo-code)**

1. If guess is less than 1 or greater than 20 → Out of range.
2. Else if guess is less than secret → Too low.
3. Else if guess is greater than secret → Too high.
4. Else → Correct guess!

### **4. Python Code**
<img width="587" height="337" alt="image" src="https://github.com/user-attachments/assets/0a86895b-1893-4335-8733-7bc329943eef" />


### **5. Understanding the Conditions**

Assume the computer's secret number is **10**.

| User Guess | Condition         | Output       |
| ---------- | ----------------- | ------------ |
| 30         | `guess > 20`      | Out of range |
| 5          | `guess < secret`  | Too low      |
| 15         | `guess > secret`  | Too high     |
| 10         | `guess == secret` | You got it!  |

### **6. Important Operators**

| Operator | Meaning                             | Example                   |
| -------- | ----------------------------------- | ------------------------- |
| `<`      | Less than                           | `5 < 10`                  |
| `>`      | Greater than                        | `15 > 10`                 |
| `==`     | Equal to                            | `10 == 10`                |
| `or`     | At least one condition must be true | `guess < 1 or guess > 20` |

### **7. Complete Program – guess_v2.py**

**File Location:**\
`/home/ubuntu/Python-Demo/guess_v2.py`
<img width="862" height="768" alt="image" src="https://github.com/user-attachments/assets/77323149-6963-4dae-aa1c-16782b87a483" />


### **8. Understanding the Program**

- Computer generates a random number between 1 and 20.
- User enters one guess.
- The attempt counter increases by 1.
- Conditional statements compare the guess with the secret number.
- The program displays the appropriate hint or success message.

**Limitation:** This version allows only **one attempt**. The next version introduces loops to allow multiple guesses until the user finds the correct number.
<img width="1563" height="315" alt="image" src="https://github.com/user-attachments/assets/129a5dab-8079-4264-b812-f23ec41e4638" />

--------------------------------------

## **Task 4: Iterations (Loops)**

### **1. What are Iterations?**

- Iterations mean repeating a block of code multiple times.
- Loops execute the same instructions as long as a specified condition is true.
- They help avoid writing the same code repeatedly.

**Real-life Examples:**

- Visiting different shops until you find a suitable T-shirt.
- Checking parking spaces until you find an empty spot.

### **2. While Loop**

- A `while` loop repeatedly executes code as long as its condition is `True`.
- It stops when the condition becomes `False`.

**Syntax:**

```
while condition:    # Code to repeat
```

### **3. Not Equal Operator (!=)**

- `!=` means **not equal to**.
- It checks whether two values are different.

Example:

```
10 != 5   # True10 != 10  # False
```

### **4. Applying While Loop to the Game**

**Condition:**

```
while guess != secret:
```

**Explanation:**

- If the guess is different from the secret number, the loop continues.
- The user gets another chance to guess.
- When the guess matches the secret number, the loop stops.

### **5. Code – While Loop with Conditions**

<img width="748" height="572" alt="image" src="https://github.com/user-attachments/assets/b88cc1a7-86b9-4c6b-973c-ce274901fc85" />


### **6. How the Loop Works**

Assume the secret number is **10**.

| Guess | Condition          | Result         |
| ----- | ------------------ | -------------- |
| 0     | `10 != 0` → True   | Loop continues |
| 5     | `10 != 5` → True   | Too low        |
| 15    | `10 != 15` → True  | Too high       |
| 10    | `10 != 10` → False | Loop stops     |

### **7. Complete Program – guess_v3.py**

**File Location:**\
`/home/ubuntu/Python-Demo/guess_v3.py`

<img width="680" height="832" alt="image" src="https://github.com/user-attachments/assets/3a3b9cf3-85b4-4386-adf9-9b2101309b3b" />

<img width="1255" height="211" alt="image" src="https://github.com/user-attachments/assets/46585459-abae-44a0-9732-0479ff384eec" />

