## **JavaScript: Simple Demo**

### **Task 1: Introduction**

### **1. What is JavaScript?**

- **JavaScript (JS)** is a popular programming language used to make websites interactive and dynamic.
- It is used in most websites we visit daily.
- Initially developed to run on client machines, mainly inside web browsers.
- With **Node.js**, JavaScript can also run on servers (server-side).

### **2. Where is JavaScript Used?**

| Environment | Purpose                         |
| ----------- | ------------------------------- |
| Client-side | Runs in the user's web browser. |
| Server-side | Runs on servers using Node.js.  |

**Examples:**

- Client-side: Interactive buttons, forms and website animations.
- Server-side: Web application logic and backend operations.

### **3. JavaScript Engines**

- JavaScript engines execute JavaScript code.
- Web browsers use JavaScript engines to run scripts.
- Node.js allows JavaScript to execute outside the browser.

### **4. Guess the Number Game**

In this room, we create a game using JavaScript.

**Game Logic:**

1. Computer randomly selects a number between 1 and 20.
2. User keeps guessing until the number is correct.
3. Computer provides hints:
   - Guess too low → Try a higher number.
   - Guess too high → Try a lower number.
   - Correct guess → You win!

### **5. Running the JavaScript Program**

**Command:**

```
node guess_v3.js
```

- `node` – Executes JavaScript using Node.js.
- `guess_v3.js` – JavaScript program file.

**Example Output:**
<img width="842" height="347" alt="image" src="https://github.com/user-attachments/assets/f768f170-871e-4d48-81ea-0764db5f6c4d" />

**Remember:** JavaScript was initially used mainly for client-side development, but Node.js made server-side JavaScript development possible.

**Room Objective:** Understand the basic structure of JavaScript programs by creating a Guess the Number game.

-------------------------------
## **Task 2: Variables**

### **1. Set Up Virtual Environment**

1. Click **Start Lab Machine**.
2. Wait for the virtual machine to load.
3. Visual Studio Code (VS Code) opens automatically.
4. Use the terminal to execute JavaScript programs.

### **2. Running JavaScript Using Node.js**

JavaScript files can be executed in two ways:

- **Web Browser:** Using the browser's Developer Tools Console (press `F12`).
- **Node.js:** Executes JavaScript files through the command line.

**In this room, we use Node.js.**

**Command:**

```
node demo.js
```

- `node` – Runs JavaScript using Node.js.
- `demo.js` – JavaScript file name.

### **3. Creating Variables**

**Variable:** A named memory location used to store data that can change during program execution.

JavaScript uses the `let` keyword to declare variables.

**Syntax:**

```
let tries = 0;
let guess = 0;
```

**Explanation:**

- `let` – Declares a variable.
- `tries` – Stores the number of attempts.
- `guess` – Stores the user's guessed number.
- `0` – Initial value of both variables.

**Remember:** Variable values can be changed later.

### **4. Creating Constants**

**Constant:** A named storage location whose value cannot be reassigned after declaration.

JavaScript uses the `const` keyword to declare constants.

**Syntax:**

```
const secret = 12;
```

- `const` – Declares a constant.
- `secret` – Stores the computer's secret number.
- Its value cannot be reassigned.

### **5. Generating a Random Number**

JavaScript uses `Math.random()` and `Math.floor()` to generate a random integer.

**Code:**

```
const secret = Math.floor(Math.random() * (20)) + 1;
```

**Explanation:**

| Expression      | Purpose                                                      |
| --------------- | ------------------------------------------------------------ |
| `Math.random()` | Generates a decimal between 0 (inclusive) and 1 (exclusive). |
| `* 20`          | Scales the number to a range below 20.                       |
| `Math.floor()`  | Rounds the number down to the nearest integer.               |
| `+ 1`           | Shifts the range to 1–20.                                    |

**Example:**

```
Math.random() = 0.372
0.372 × 20 = 7.44
Math.floor(7.44) = 7
7 + 1 = 8
```

Result: `secret = 8`

**Final Range:** 1 to 20 (both included).

### **6. Displaying Output**

JavaScript uses `console.log()` to display messages or output on the screen.

**Code:**

```
console.log("I'm thinking of a number between 1 and 20");
```

**Output:**

```
I'm thinking of a number between 1 and 20
```

### **8. Python vs JavaScript**

| Python               | JavaScript      | Purpose                  |
| -------------------- | --------------- | ------------------------ |
| `import random`      | `Math.random()` | Random number generation |
| Variable assignment  | `let`           | Declares variables       |
| No direct equivalent | `const`         | Declares constants       |
| `print()`            | `console.log()` | Displays output          |

<img width="1562" height="432" alt="image" src="https://github.com/user-attachments/assets/6e36ac04-b14e-4a6f-b62b-e4fcf9e9869e" />

------------------------
# **Task 3: Prompting the User for Input**

## **1. Taking User Input**

To allow the user to enter a guess, JavaScript uses `rl.question()`.

<img width="551" height="105" alt="image" src="https://github.com/user-attachments/assets/e69b8a85-5ea4-4c1a-9f90-e9a4152aeff7" />

- `rl.question()` displays a message and waits for the user's input.
- `text` stores the input as a **string**.
- `parseInt(text, 10)` converts the string into an **integer (base 10)**.
- `await` pauses execution until the user enters a value.

## **2. Importing Required Modules**

Node.js needs additional modules to accept command-line input.

<img width="682" height="160" alt="image" src="https://github.com/user-attachments/assets/a7258b13-3ee0-4913-b7c8-fc52d5c08e0f" />


| Code                         | Purpose                                                 |
| ---------------------------- | ------------------------------------------------------- |
| `readline/promises`          | Allows the program to ask questions and wait for input. |
| `stdin`                      | Standard input, usually the keyboard.                   |
| `stdout`                     | Standard output, usually the screen.                    |
| `input` and `output`         | Renamed `stdin` and `stdout`.                           |
| `readline.createInterface()` | Creates an interface for user input and output.         |
| `rl`                         | Variable storing the readline interface.                |

## **3. Clean Execution**

After accepting input, the readline interface must be closed using `rl.close()`.

<img width="996" height="323" alt="image" src="https://github.com/user-attachments/assets/ee9b2f96-90de-4447-9eed-3a6a243555c3" />

- `try`: Contains the code that needs to execute.
- `finally`: Executes cleanup code when the `try` block finishes.
- `rl.close()`: Closes the readline interface.

## **4. Complete Program –&#x20;**`guess_v1.js`

**Location:** `/home/ubuntu/JavaScript-Demo`

<img width="1001" height="712" alt="image" src="https://github.com/user-attachments/assets/1ee31cfb-73ae-4de4-9307-dfd1db73726a" />

## **5. Program Execution Flow**

1. Import the required modules.
2. Create the readline interface (`rl`).
3. Generate a random number between 1 and 20 and store it in `secret`.
4. Initialize `tries` and `guess`.
5. Display the guessing instruction.
6. Ask the user to enter a number using `rl.question()`.
7. Store the input in `text`.
8. Convert the input into an integer using `parseInt()`.
9. Increase the number of attempts by 1.
10. Close the readline interface using `rl.close()`.

## **6. What’s Missing?**

The program accepts the user's guess but does not tell them whether the guess is correct or incorrect.
<img width="1585" height="191" alt="image" src="https://github.com/user-attachments/assets/413fd6af-014b-4f1e-8234-14f9c4a90ed9" />

--------------------------------
# **Task 4: Conditional Statements**

## **1. Why Use Conditional Statements?**

Conditional statements allow the program to **evaluate the user's guess** and provide feedback.

The program follows four conditions:

1. If the guess is outside the range `1–20`, display **out of range**.
2. If the guess is less than `secret`, display **too low**.
3. If the guess is greater than `secret`, display **too high**.
4. If none of the above conditions are true, the guess is correct.

## **2. If / Else If / Else**

<img width="651" height="372" alt="image" src="https://github.com/user-attachments/assets/00f8ce02-d6fe-46c8-a195-0cd8c701e59f" />


### **Explanation**

\| Statement | Meaning |\
\|---|---|\
\| `if` | Checks the first condition. |\
\| `else if` | Checks another condition only if the previous condition is false. |\
\| `else` | Executes when all previous conditions are false. |\
\| `||` | Logical OR operator. At least one condition must be true. |\
\| `console.log()` | Displays a message on the screen. |

**Condition breakdown:**

- `guess < 1 || guess > 20`: Checks whether the guess is outside the valid range.
- `guess < secret`: Checks whether the guess is too low.
- `guess > secret`: Checks whether the guess is too high.
- `else`: If all conditions are false, the guess is equal to `secret`.

## **3. Complete Program –&#x20;**`guess_v2.js`

**Location:** `/home/ubuntu/JavaScript-Demo`

<img width="803" height="867" alt="image" src="https://github.com/user-attachments/assets/6aed6fde-3152-459d-a063-61878c0cd0bc" />


## **4. Program Execution**

Run the program using:

```
node guess_v2.js
```

**Example output:**
<img width="683" height="176" alt="image" src="https://github.com/user-attachments/assets/9379d03d-c1de-4960-86e4-78ed18f20bd7" />


The output depends on the randomly generated `secret` number.

## **5. What’s Missing?**

The program currently gives the user **only one chance** to guess the number.

In the next task, a loop will be introduced to allow multiple guesses until the user finds the correct number.
<img width="1267" height="277" alt="image" src="https://github.com/user-attachments/assets/2167033c-0b6c-4438-a611-2e714ace4bc1" />

-----------
# **Task 5: Iterations**

## **1. What Are Iterations?**

**Iteration** means repeating a set of instructions until a particular condition is met.

Previously, the program allowed only one guess. Now, we use a `while` loop to give the user multiple chances until they guess the correct number.

## **2. While Loop**
<img width="490" height="133" alt="image" src="https://github.com/user-attachments/assets/6db4ecc7-6657-4a4a-aca7-25e01ba763d7" />


- `while`: Repeats the code as long as the condition is true.
- `guess`: Stores the user's current guess.
- `secret`: Stores the randomly generated number.
- `!==`: Means **not equal to**.

The loop continues while `guess` is not equal to `secret`. It stops when the user guesses correctly.

## **3. Instructions Inside the Loop**

<img width="797" height="512" alt="image" src="https://github.com/user-attachments/assets/551b93fe-985b-48ee-a0ba-f8752accd478" />


**What happens inside the loop?**

1. Ask the user to enter a guess.
2. Convert the input into an integer using `parseInt()`.
3. Increase the attempt counter using `tries = tries + 1`.
4. Check whether the guess is within the range `1–20`.
5. Compare the guess with the secret number.
6. Display feedback.
7. Repeat until the correct number is guessed.

## **4. Complete Program –&#x20;**`guess_v3.js`

**Location:** `/home/ubuntu/JavaScript-Demo`

<img width="778" height="881" alt="image" src="https://github.com/user-attachments/assets/15a83b00-1c37-4d1d-99f2-a7b6d9fc47ac" />

## **5. Running the Program**

Run the following command:

```
node guess_v3.js
```

**Example terminal output:**
<img width="472" height="315" alt="image" src="https://github.com/user-attachments/assets/8748b03a-e339-4ac5-9a24-ea3410cdcdb5" />


## **6. Important Points**

- `while (guess !== secret)` keeps the game running until the correct guess.
- Every new guess is checked inside the loop.
- `tries` counts the total number of attempts.
- The secret number is randomly generated every time the program runs.
- `rl.close()` closes the readline interface after the loop finishes.
<img width="1176" height="332" alt="image" src="https://github.com/user-attachments/assets/dc0e686a-3a4f-4164-b357-6a41adc6974b" />

