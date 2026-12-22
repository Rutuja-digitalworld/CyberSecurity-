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

```
import randomsecret = random.randint(1, 20)tries = 0guess = 0print("I'm thinking of a number between 1 and 20")
```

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

```
text = input("Take a guess: ")guess = int(text)tries = tries + 1
```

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

`/home/ubuntu/Python-Demo/guess_v1.py`

```
import random  # Import random modulesecret = random.randint(1, 20)tries = 0guess = 0print("I'm thinking of a number between 1 and 20")text = input("Take a guess: ")guess = int(text)tries = tries + 1
```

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

