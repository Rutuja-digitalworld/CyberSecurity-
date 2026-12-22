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

