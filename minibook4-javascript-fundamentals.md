# 📕 Mini-Book 4 — JavaScript Fundamentals & DOM Manipulation
### Web Development Crash Course Series · Book 4 of 4

---

> **Series Context:** This is the fourth and final mini-book in the *Web Development Crash Course* series. By now you should be comfortable writing HTML structure (Book 1), styling with CSS (Book 2), and thinking responsively (Book 3). This book adds **behaviour** — making your pages dynamic, interactive, and alive.

---

## 📖 Table of Contents

1. [What Is JavaScript?](#chapter-1)
2. [Variables, Data Types & Operators](#chapter-2)
3. [Conditions and Decision Making](#chapter-3)
4. [Loops and Iteration](#chapter-4)
5. [Functions — From Basic to Intermediate](#chapter-5)
6. [Arrays and Objects](#chapter-6)
7. [The DOM — Document Object Model](#chapter-7)
8. [DOM Manipulation in Depth](#chapter-8)
9. [Events and Event Handling](#chapter-9)
10. [Basic Form Validation](#chapter-10)
11. [Introduction to Asynchronous JavaScript](#chapter-11)
12. [Writing Clean and Maintainable JS](#chapter-12)
13. [Capstone Project](#chapter-13)
14. [Global Series Recap](#global-recap)

---

<a name="chapter-1"></a>
## Chapter 1 — What Is JavaScript?

### 1.1 The Role of JavaScript on the Web

Every website you visit is built with three core technologies working together:

| Technology | Role | Example |
|---|---|---|
| **HTML** | Structure & content | A button exists on the page |
| **CSS** | Visual presentation | The button is blue and rounded |
| **JavaScript** | Behaviour & interactivity | Clicking the button opens a modal |

JavaScript is a **programming language** that runs directly inside your web browser. Unlike HTML and CSS which are declarative (you describe *what* you want), JavaScript is imperative — you write step-by-step instructions for the browser to follow.

### 1.2 How JavaScript Works in the Browser

When a browser loads a web page:

1. It downloads the HTML file
2. It parses the HTML and builds the **DOM** (a tree of all page elements)
3. It downloads and applies CSS
4. It downloads and **executes** JavaScript

JavaScript can then read, modify, and respond to everything on the page.

```
Browser
  └── HTML Parser → DOM Tree
  └── CSS Parser  → Styles
  └── JS Engine   → Runs your code → Can modify DOM & Styles
```

The JavaScript engine built into browsers (V8 in Chrome, SpiderMonkey in Firefox) is incredibly fast — modern JS runs millions of operations per second.

### 1.3 Where to Write JavaScript

**Option 1 — Inline (not recommended for real projects):**
```html
<button onclick="alert('Hello!')">Click me</button>
```

**Option 2 — Internal `<script>` tag:**
```html
<!DOCTYPE html>
<html>
<head>
  <title>My Page</title>
</head>
<body>
  <h1>Hello World</h1>

  <script>
    console.log("JavaScript is running!");
  </script>
</body>
```

**Option 3 — External file (best practice):**
```html
<!-- In your HTML, just before </body> -->
<script src="script.js"></script>
```

```javascript
// script.js
console.log("JavaScript loaded from external file!");
```

> ✅ **Best practice:** Always place your `<script>` tag just before the closing `</body>` tag. This ensures the HTML is fully loaded before your JS tries to interact with it.

### 1.4 The Browser Console

Your most important development tool is the **browser console**:

- **Chrome / Edge:** Press `F12` → click the **Console** tab
- **Firefox:** Press `F12` → click **Console**

You can type JavaScript directly there and see results immediately. Use it constantly while learning.

```javascript
// Try these in your browser console right now:
console.log("Hello, world!");       // Prints a message
console.log(2 + 2);                 // Prints 4
console.log(typeof "hello");        // Prints "string"
```

### 1.5 Comments in JavaScript

```javascript
// This is a single-line comment — the browser ignores this line

/*
  This is a multi-line comment.
  Useful for longer explanations.
*/

let name = "Alice"; // You can also comment at the end of a line
```

---

### 📝 Chapter 1 Exercises

1. Create an HTML file, link an external `script.js`, and use `console.log()` to print your name, age, and a favourite colour. Open the browser console to verify.
2. Try writing a multi-line comment that describes what your script does.

---

### 🔁 Chapter 1 Summary

- JavaScript adds **behaviour** to web pages (HTML = structure, CSS = style, JS = behaviour)
- It runs inside the **browser's JavaScript engine**
- Always load external scripts just before `</body>`
- The **browser console** (`F12`) is your best learning and debugging tool
- Use `console.log()` to print output while developing

---

<a name="chapter-2"></a>
## Chapter 2 — Variables, Data Types & Operators

### 2.1 Variables

A variable is a **named container** for storing a value. JavaScript has three keywords for declaring variables:

```javascript
var oldWay = "avoid this";      // Old (ES5) — avoid in modern code
let message = "Hello!";         // Modern — for values that can change
const PI = 3.14159;             // Modern — for values that must NOT change
```

> 🔑 **Rule of thumb:** Use `const` by default. Use `let` only when you know the value needs to change. Avoid `var`.

```javascript
const siteName = "My Portfolio";  // This will never change ✅
let score = 0;                    // Score will increase ✅
score = score + 10;               // Updating let is fine ✅

const taxRate = 0.2;
taxRate = 0.3;                    // ❌ Error! Cannot reassign a const
```

**Naming rules:**
- Must start with a letter, `_`, or `$`
- No spaces — use `camelCase`: `userName`, `totalPrice`
- Case-sensitive: `name` and `Name` are different variables
- Avoid reserved words: `let`, `const`, `function`, `if`, etc.

### 2.2 Data Types

JavaScript has several built-in data types:

#### Strings
Text values, wrapped in quotes (single, double, or backticks):

```javascript
let firstName = "Alice";
let lastName = 'Smith';
let greeting = `Hello, ${firstName}!`;  // Template literal — very useful!

console.log(greeting);  // "Hello, Alice!"
console.log(firstName.length);   // 5
console.log(firstName.toUpperCase());  // "ALICE"
console.log(firstName + " " + lastName);  // "Alice Smith" (concatenation)
```

**Useful string methods:**

```javascript
let sentence = "  Hello, World!  ";

sentence.trim()             // "Hello, World!" (removes spaces at ends)
sentence.toLowerCase()      // "  hello, world!  "
sentence.toUpperCase()      // "  HELLO, WORLD!  "
sentence.includes("World")  // true
sentence.replace("World", "JavaScript")  // "  Hello, JavaScript!  "
sentence.split(", ")        // ["  Hello", "World!  "]
"hello".charAt(0)           // "h"
"hello".indexOf("l")        // 2
```

#### Numbers
JavaScript has only one number type (no separate int/float):

```javascript
let age = 25;
let price = 9.99;
let negative = -42;
let bigNumber = 1_000_000;  // Underscores allowed for readability

// Math operations
console.log(10 + 3);   // 13
console.log(10 - 3);   // 7
console.log(10 * 3);   // 30
console.log(10 / 3);   // 3.3333...
console.log(10 % 3);   // 1 (remainder / modulo)
console.log(10 ** 3);  // 1000 (exponentiation)

// Useful Math methods
Math.round(4.7);   // 5
Math.floor(4.9);   // 4 (rounds DOWN)
Math.ceil(4.1);    // 5 (rounds UP)
Math.abs(-10);     // 10 (absolute value)
Math.max(3, 7, 2); // 7
Math.min(3, 7, 2); // 2
Math.random();     // Random number between 0 and 1
```

#### Booleans
Only two values: `true` or `false`:

```javascript
let isLoggedIn = true;
let hasPermission = false;
let isAdult = age >= 18;   // Evaluated to true or false
```

#### Null and Undefined

```javascript
let selectedColor = null;       // Deliberately empty — "no value"
let userInput;                  // Declared but not assigned — undefined
console.log(userInput);         // undefined
```

> ⚠️ `null` = intentional absence of value. `undefined` = value not yet assigned. Both mean "no value", but use `null` when you set it yourself.

#### The `typeof` Operator

```javascript
typeof "hello"      // "string"
typeof 42           // "number"
typeof true         // "boolean"
typeof undefined    // "undefined"
typeof null         // "object" ← known quirk in JavaScript!
typeof []           // "object"
typeof {}           // "object"
typeof function(){} // "function"
```

### 2.3 Type Conversion

JavaScript sometimes converts types automatically (**implicit coercion**), which can be confusing:

```javascript
"5" + 3       // "53" — number 3 becomes a string!
"5" - 3       // 2   — string "5" becomes a number
"5" * "2"     // 10  — both become numbers
true + 1      // 2   — true becomes 1
false + 1     // 1   — false becomes 0
```

**Explicit conversion** (always safer):

```javascript
Number("42")      // 42
Number("hello")   // NaN (Not a Number)
String(42)        // "42"
Boolean(0)        // false
Boolean("")       // false
Boolean("hello")  // true
Boolean(1)        // true
parseInt("42px")  // 42 (parses the leading number)
parseFloat("3.14abc")  // 3.14
```

### 2.4 Operators

#### Arithmetic Operators
```javascript
let x = 10;
x++;    // x is now 11 (increment by 1)
x--;    // x is now 10 (decrement by 1)
x += 5; // x is now 15 (same as x = x + 5)
x -= 3; // x is now 12
x *= 2; // x is now 24
x /= 4; // x is now 6
x %= 4; // x is now 2 (remainder of 6 / 4)
```

#### Comparison Operators

```javascript
5 == "5"    // true  — loose equality (checks value, ignores type)
5 === "5"   // false — strict equality (checks value AND type)
5 != "5"    // false — loose inequality
5 !== "5"   // true  — strict inequality
10 > 5      // true
10 < 5      // false
10 >= 10    // true
10 <= 9     // false
```

> ✅ **Always use `===` and `!==`** (strict equality). They are predictable and avoid confusing type coercion bugs.

#### Logical Operators

```javascript
true && true    // true  — AND: both must be true
true && false   // false
false || true   // true  — OR: at least one must be true
false || false  // false
!true           // false — NOT: inverts the value
!false          // true
```

**Practical example:**
```javascript
let age = 20;
let hasTicket = true;

let canEnter = age >= 18 && hasTicket;  // true
let mustCheck = age < 18 || !hasTicket; // false
```

#### Nullish Coalescing Operator `??`

```javascript
let username = null;
let displayName = username ?? "Guest";  // "Guest"
// If username is null or undefined, use "Guest"

let savedScore = 0;
let score = savedScore ?? 100;  // 0 (0 is not null/undefined!)
// Use ?? instead of || when 0 or "" are valid values
```

---

### 📝 Chapter 2 Exercises

1. Declare a `const` for your full name and a `let` for your age. Log a template literal like: `"My name is Alice and I am 25 years old."`
2. Calculate the price of 3 items at $12.99 each with 20% tax. Store each step in a variable and log the final total.
3. Use `typeof` to check the type of: `"hello"`, `42`, `true`, `null`, and an undeclared variable.
4. Write expressions using `&&` and `||` to determine if a user can access premium content: they must be logged in AND (be a subscriber OR have a trial).

---

### 🔁 Chapter 2 Summary

- `const` for fixed values, `let` for values that change — avoid `var`
- Core types: **string**, **number**, **boolean**, **null**, **undefined**
- Template literals `` `Hello ${name}` `` are the modern way to build strings
- Always use **strict equality** `===`, not `==`
- Logical operators `&&`, `||`, `!` combine conditions

---

<a name="chapter-3"></a>
## Chapter 3 — Conditions and Decision Making

### 3.1 The `if` Statement

The most fundamental decision-making tool:

```javascript
let temperature = 28;

if (temperature > 25) {
  console.log("It's hot outside!");
}
```

### 3.2 `if...else`

```javascript
let hour = 14;

if (hour < 12) {
  console.log("Good morning!");
} else {
  console.log("Good afternoon!");
}
```

### 3.3 `if...else if...else`

```javascript
let score = 72;

if (score >= 90) {
  console.log("Grade: A");
} else if (score >= 80) {
  console.log("Grade: B");
} else if (score >= 70) {
  console.log("Grade: C");
} else if (score >= 60) {
  console.log("Grade: D");
} else {
  console.log("Grade: F");
}
// Prints: "Grade: C"
```

### 3.4 Truthy and Falsy Values

In JavaScript, every value has an inherent "truthiness":

**Falsy values** (treated as `false` in conditions):
```javascript
false
0
""          // empty string
null
undefined
NaN
```

**Truthy values** (everything else):
```javascript
true
1           // any non-zero number
"hello"     // any non-empty string
[]          // even an empty array!
{}          // even an empty object!
```

**Practical use:**
```javascript
let username = "";

if (username) {
  console.log("Welcome, " + username);
} else {
  console.log("Please enter your name");  // This runs — "" is falsy
}
```

### 3.5 The `switch` Statement

Better than long `if...else if` chains when comparing one value to many options:

```javascript
let day = "Monday";

switch (day) {
  case "Monday":
  case "Tuesday":
  case "Wednesday":
  case "Thursday":
  case "Friday":
    console.log("Weekday");
    break;
  case "Saturday":
  case "Sunday":
    console.log("Weekend");
    break;
  default:
    console.log("Invalid day");
}
```

> ⚠️ Don't forget `break`! Without it, execution "falls through" to the next case.

### 3.6 Ternary Operator

A concise shorthand for simple `if...else`:

```javascript
// Syntax: condition ? valueIfTrue : valueIfFalse

let age = 20;
let status = age >= 18 ? "adult" : "minor";
console.log(status);  // "adult"

// Compare to the verbose version:
let status2;
if (age >= 18) {
  status2 = "adult";
} else {
  status2 = "minor";
}
```

**Use ternary for simple assignments, not complex logic:**
```javascript
// ✅ Good — simple, readable
let buttonLabel = isLoading ? "Loading..." : "Submit";

// ❌ Avoid — nested ternaries are hard to read
let grade = score >= 90 ? "A" : score >= 80 ? "B" : score >= 70 ? "C" : "F";
```

### 3.7 Short-Circuit Evaluation

Logical operators can be used cleverly for conditionals:

```javascript
// && returns the first falsy value, or the last value if all are truthy
let user = { name: "Alice" };
let name = user && user.name;  // "Alice"

// || returns the first truthy value
let displayName = "" || "Anonymous";  // "Anonymous"

// Practical: Show an element only if a condition is true
let isAdmin = true;
isAdmin && console.log("Show admin panel");  // Prints the message
```

---

### 📝 Chapter 3 Exercises

1. Write an `if...else` that checks if a number is positive, negative, or zero.
2. Build a grade calculator using `if...else if` — take a numeric score and output a letter grade.
3. Rewrite your grade output for just pass/fail using the ternary operator.
4. Build a `switch` statement that takes a month number (1–12) and logs the season (spring, summer, autumn, winter).

---

### 🔁 Chapter 3 Summary

- `if`, `else if`, `else` handle branching logic
- Every value is either **truthy** or **falsy** — leverage this for clean conditions
- `switch` is cleaner than long chains when matching one value against many
- The **ternary operator** `? :` is a concise `if...else` for simple assignments
- `&&` and `||` can short-circuit to provide default values

---

<a name="chapter-4"></a>
## Chapter 4 — Loops and Iteration

Loops let you repeat a block of code multiple times without writing it out over and over.

### 4.1 The `for` Loop

Best when you know exactly how many times to repeat:

```javascript
// Syntax: for (initialise; condition; increment) { ... }

for (let i = 0; i < 5; i++) {
  console.log("Iteration number: " + i);
}
// Prints: 0, 1, 2, 3, 4
```

**Step-by-step breakdown:**
1. `let i = 0` — start counter at 0
2. `i < 5` — keep looping while this is true
3. `i++` — after each loop, add 1 to i

**Practical example — building a table:**
```javascript
for (let i = 1; i <= 10; i++) {
  console.log(`${i} × 7 = ${i * 7}`);
}
// 1 × 7 = 7
// 2 × 7 = 14
// ...
```

### 4.2 The `while` Loop

Best when you don't know in advance how many iterations you need:

```javascript
let count = 0;

while (count < 5) {
  console.log("Count is: " + count);
  count++;  // ⚠️ Always update your condition, or you get an infinite loop!
}
```

### 4.3 The `do...while` Loop

Like `while`, but **always runs at least once**:

```javascript
let userInput;

do {
  userInput = prompt("Enter a number greater than 10:");
} while (Number(userInput) <= 10);

console.log("You entered: " + userInput);
```

### 4.4 `break` and `continue`

```javascript
// break — exit the loop entirely
for (let i = 0; i < 10; i++) {
  if (i === 5) break;
  console.log(i);  // Prints 0, 1, 2, 3, 4
}

// continue — skip this iteration, continue to the next
for (let i = 0; i < 10; i++) {
  if (i % 2 === 0) continue;  // Skip even numbers
  console.log(i);  // Prints 1, 3, 5, 7, 9
}
```

### 4.5 Looping Over Arrays

The **most common** use of loops in real JavaScript:

```javascript
const fruits = ["apple", "banana", "cherry", "date"];

// Classic for loop
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}

// for...of loop — cleaner, modern syntax
for (const fruit of fruits) {
  console.log(fruit);
}

// forEach method — functional style
fruits.forEach(function(fruit) {
  console.log(fruit);
});

// Arrow function shorthand
fruits.forEach(fruit => console.log(fruit));
```

### 4.6 Nested Loops

Loops inside loops:

```javascript
// Build a multiplication table
for (let row = 1; row <= 3; row++) {
  for (let col = 1; col <= 3; col++) {
    process.stdout.write(`${row * col}\t`);  // \t = tab
  }
  console.log();  // New line after each row
}
// 1  2  3
// 2  4  6
// 3  6  9
```

> ⚠️ Nested loops can get slow. Avoid going more than 2–3 levels deep for performance.

---

### 📝 Chapter 4 Exercises

1. Use a `for` loop to print all even numbers from 0 to 20.
2. Use a `while` loop to calculate the sum of all integers from 1 to 100.
3. Loop over this array and log only the items that are longer than 4 characters: `["cat", "elephant", "dog", "butterfly", "ant"]`
4. Use a nested loop to print a 5×5 grid of asterisks `*`.

---

### 🔁 Chapter 4 Summary

- `for` when you know the count, `while` when you don't
- `do...while` guarantees at least one execution
- `break` exits a loop, `continue` skips to the next iteration
- `for...of` is the modern, clean way to loop over arrays
- Loops are the backbone of working with collections of data

---

<a name="chapter-5"></a>
## Chapter 5 — Functions: From Basic to Intermediate

Functions are **reusable blocks of code** — one of the most important concepts in programming.

### 5.1 Declaring and Calling Functions

```javascript
// Declaration
function greet() {
  console.log("Hello, world!");
}

// Calling (invoking) the function
greet();  // "Hello, world!"
greet();  // "Hello, world!" — called again
```

### 5.2 Parameters and Arguments

```javascript
// Parameters: the names listed in the function definition
function greet(name) {
  console.log("Hello, " + name + "!");
}

// Arguments: the actual values passed when calling
greet("Alice");   // "Hello, Alice!"
greet("Bob");     // "Hello, Bob!"
```

**Multiple parameters:**
```javascript
function add(a, b) {
  console.log(a + b);
}

add(3, 7);    // 10
add(10, 20);  // 30
```

**Default parameters (ES6+):**
```javascript
function greet(name = "stranger") {
  console.log("Hello, " + name + "!");
}

greet("Alice");  // "Hello, Alice!"
greet();         // "Hello, stranger!" — default is used
```

### 5.3 Return Values

Functions can **compute and return** a value:

```javascript
function add(a, b) {
  return a + b;  // Returns the result to whoever called the function
}

let result = add(3, 7);
console.log(result);  // 10

// You can use the return value directly
console.log(add(5, 5) * 2);  // 20
```

> ⚠️ `return` immediately exits the function. Code after `return` never runs.

**Practical example:**
```javascript
function calculateTax(price, taxRate = 0.2) {
  return price * taxRate;
}

function calculateTotal(price) {
  const tax = calculateTax(price);
  return price + tax;
}

console.log(calculateTotal(100));  // 120
console.log(calculateTotal(50));   // 60
```

### 5.4 Function Expressions

You can assign a function to a variable:

```javascript
const greet = function(name) {
  return "Hello, " + name + "!";
};

console.log(greet("Alice"));  // "Hello, Alice!"
```

### 5.5 Arrow Functions (ES6)

A concise modern syntax for functions:

```javascript
// Full arrow function
const greet = (name) => {
  return "Hello, " + name + "!";
};

// If single parameter — parentheses optional
const greet = name => {
  return "Hello, " + name + "!";
};

// If body is a single expression — curly braces and return optional
const greet = name => "Hello, " + name + "!";

// No parameters — empty parentheses required
const sayHello = () => "Hello!";

// Multiple parameters always need parentheses
const add = (a, b) => a + b;
```

**Arrow functions are perfect for callbacks:**
```javascript
const numbers = [1, 2, 3, 4, 5];

// Old way
const doubled = numbers.map(function(n) { return n * 2; });

// Arrow function way — much cleaner!
const doubled = numbers.map(n => n * 2);

console.log(doubled);  // [2, 4, 6, 8, 10]
```

### 5.6 Scope

**Scope** determines where a variable is accessible:

```javascript
// Global scope — accessible everywhere
let globalVar = "I'm global";

function myFunction() {
  // Local (function) scope — only accessible inside this function
  let localVar = "I'm local";
  console.log(globalVar);   // ✅ Works
  console.log(localVar);    // ✅ Works
}

myFunction();
console.log(globalVar);     // ✅ Works
console.log(localVar);      // ❌ Error — localVar is not defined here
```

**Block scope with `let` and `const`:**
```javascript
if (true) {
  let blockVar = "I'm in a block";
  const blockConst = "Me too";
  console.log(blockVar);    // ✅ Works inside the block
}
console.log(blockVar);      // ❌ Error — block scope!
```

### 5.7 Higher-Order Functions

Functions that take other functions as arguments:

```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// .filter() — keeps items where the function returns true
const evens = numbers.filter(n => n % 2 === 0);
console.log(evens);  // [2, 4, 6, 8, 10]

// .map() — transforms each item
const squared = numbers.map(n => n * n);
console.log(squared);  // [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

// .reduce() — combines all items into a single value
const sum = numbers.reduce((accumulator, current) => accumulator + current, 0);
console.log(sum);  // 55

// .find() — returns the first item that matches
const firstBig = numbers.find(n => n > 7);
console.log(firstBig);  // 8

// .some() — true if at least one item matches
const hasNegative = numbers.some(n => n < 0);
console.log(hasNegative);  // false

// .every() — true if ALL items match
const allPositive = numbers.every(n => n > 0);
console.log(allPositive);  // true
```

---

### 📝 Chapter 5 Exercises

1. Write a function `isEven(n)` that returns `true` if `n` is even, `false` otherwise.
2. Write a function `formatCurrency(amount, currency = "USD")` that returns a formatted string like `"$42.00 USD"`.
3. Rewrite `formatCurrency` as an arrow function.
4. Given `const prices = [12.5, 7.99, 23.0, 5.49, 18.75]`, use `.filter()` to find items under $10, then `.map()` to apply a 10% discount to the remaining items.

---

### 🔁 Chapter 5 Summary

- Functions encapsulate reusable logic — `function name(params) { return value; }`
- **Arrow functions** `() => {}` are concise and ideal for callbacks
- **Default parameters** provide fallback values
- **Scope** determines where variables live — prefer `let`/`const` for their predictable block scope
- Higher-order functions like `.map()`, `.filter()`, `.reduce()` are essential for working with data

---

<a name="chapter-6"></a>
## Chapter 6 — Arrays and Objects

### 6.1 Arrays

An **array** is an ordered list of values:

```javascript
const fruits = ["apple", "banana", "cherry"];
const numbers = [1, 2, 3, 4, 5];
const mixed = ["hello", 42, true, null];      // Can mix types
const nested = [[1, 2], [3, 4], [5, 6]];     // Arrays within arrays
```

**Accessing elements:**
```javascript
const fruits = ["apple", "banana", "cherry"];
console.log(fruits[0]);    // "apple"    (index starts at 0!)
console.log(fruits[2]);    // "cherry"
console.log(fruits.length); // 3
console.log(fruits[fruits.length - 1]);  // "cherry" (last item)
```

**Modifying arrays:**
```javascript
const fruits = ["apple", "banana", "cherry"];

fruits.push("date");          // Add to END → ["apple", "banana", "cherry", "date"]
fruits.pop();                 // Remove from END → ["apple", "banana", "cherry"]
fruits.unshift("avocado");    // Add to START → ["avocado", "apple", "banana", "cherry"]
fruits.shift();               // Remove from START → ["apple", "banana", "cherry"]

fruits[1] = "blueberry";      // Replace item → ["apple", "blueberry", "cherry"]
```

**Essential array methods:**
```javascript
const nums = [3, 1, 4, 1, 5, 9, 2, 6];

// Sorting
nums.sort((a, b) => a - b);      // [1, 1, 2, 3, 4, 5, 6, 9] ascending
nums.sort((a, b) => b - a);      // [9, 6, 5, 4, 3, 2, 1, 1] descending

// Slicing (doesn't modify original)
const first3 = nums.slice(0, 3); // First 3 elements

// Joining
const fruits = ["apple", "banana", "cherry"];
console.log(fruits.join(", "));    // "apple, banana, cherry"
console.log(fruits.join(" | "));   // "apple | banana | cherry"

// Searching
console.log(fruits.includes("banana"));  // true
console.log(fruits.indexOf("cherry"));   // 2

// Spread operator — copy or combine arrays
const moreFruits = [...fruits, "date", "elderberry"];
const combined = [...nums, ...moreFruits];
```

### 6.2 Destructuring Arrays

A clean way to extract values from arrays:

```javascript
const coordinates = [40.7128, -74.0060];

// Old way
const lat = coordinates[0];
const lng = coordinates[1];

// Destructuring
const [lat, lng] = coordinates;
console.log(lat);  // 40.7128
console.log(lng);  // -74.0060

// Skip elements
const [first, , third] = [1, 2, 3];
console.log(first, third);  // 1 3

// Rest elements
const [head, ...tail] = [1, 2, 3, 4, 5];
console.log(head);  // 1
console.log(tail);  // [2, 3, 4, 5]
```

### 6.3 Objects

An **object** stores related data as **key-value pairs**:

```javascript
const person = {
  firstName: "Alice",
  lastName: "Smith",
  age: 30,
  isStudent: false,
  address: {
    city: "London",
    country: "UK"
  }
};
```

**Accessing properties:**
```javascript
// Dot notation (preferred)
console.log(person.firstName);         // "Alice"
console.log(person.address.city);      // "London"

// Bracket notation (needed for dynamic keys or keys with special characters)
console.log(person["firstName"]);      // "Alice"
const key = "age";
console.log(person[key]);              // 30
```

**Modifying objects:**
```javascript
person.age = 31;                     // Update existing property
person.email = "alice@example.com";  // Add new property
delete person.isStudent;             // Remove a property
```

**Object methods** (functions inside objects):
```javascript
const person = {
  firstName: "Alice",
  lastName: "Smith",
  getFullName() {
    return `${this.firstName} ${this.lastName}`;
  }
};

console.log(person.getFullName());  // "Alice Smith"
```

> 🔑 **`this`** inside a method refers to the object itself.

### 6.4 Destructuring Objects

```javascript
const person = { name: "Alice", age: 30, city: "London" };

// Old way
const name = person.name;
const age = person.age;

// Destructuring
const { name, age } = person;
console.log(name, age);  // "Alice" 30

// Rename while destructuring
const { name: fullName, city: location } = person;
console.log(fullName, location);  // "Alice" "London"

// Default values
const { name, country = "Unknown" } = person;
console.log(country);  // "Unknown" (not in object, uses default)
```

**Destructuring in function parameters:**
```javascript
function displayUser({ name, age, city = "Unknown" }) {
  console.log(`${name}, age ${age}, from ${city}`);
}

displayUser(person);  // "Alice, age 30, from London"
```

### 6.5 Useful Object Methods

```javascript
const person = { name: "Alice", age: 30, city: "London" };

Object.keys(person)    // ["name", "age", "city"]
Object.values(person)  // ["Alice", 30, "London"]
Object.entries(person) // [["name","Alice"], ["age",30], ["city","London"]]

// Spread to copy or merge objects
const copy = { ...person };
const updated = { ...person, age: 31, email: "alice@example.com" };
```

**Looping over object entries:**
```javascript
for (const [key, value] of Object.entries(person)) {
  console.log(`${key}: ${value}`);
}
// name: Alice
// age: 30
// city: London
```

---

### 📝 Chapter 6 Exercises

1. Create an array of 5 product names. Use `.push()`, `.pop()`, `.unshift()`. Log the array after each change.
2. Given an array of prices, use `.filter()` to remove prices below $5 and `.reduce()` to sum the remaining prices.
3. Create an object representing a book (title, author, year, pages, genre). Write a method `getSummary()` that returns a sentence like: `"'The Hobbit' by Tolkien (1937), 310 pages."`
4. Destructure the top 3 items from an array and the `name` and `email` from a user object.

---

### 🔁 Chapter 6 Summary

- Arrays are ordered, zero-indexed lists — use `.push()`, `.pop()`, `.map()`, `.filter()`, `.reduce()` constantly
- Objects store named key-value pairs — accessed with dot or bracket notation
- **Destructuring** (`const { name } = obj` / `const [a, b] = arr`) makes extracting values clean
- The **spread operator** `...` copies and combines arrays and objects
- `Object.keys()`, `.values()`, `.entries()` let you iterate over object data

---

<a name="chapter-7"></a>
## Chapter 7 — The DOM: Document Object Model

### 7.1 What Is the DOM?

When the browser loads your HTML, it doesn't just display it — it **parses** it and creates a live, structured tree called the **DOM (Document Object Model)**.

```
Document
└── html
    ├── head
    │   ├── title
    │   └── meta
    └── body
        ├── header
        │   └── h1  "Welcome"
        ├── main
        │   ├── p   "Hello World"
        │   └── button  "Click me"
        └── footer
```

Every HTML element becomes a **node** in this tree. JavaScript can:
- **Read** any node (get its text, attributes, styles)
- **Modify** any node (change text, add classes, update styles)
- **Create** new nodes (add elements dynamically)
- **Delete** nodes (remove elements entirely)
- **Listen** for events (clicks, typing, scrolling)

### 7.2 The `document` Object

The `document` object is your gateway to the DOM. It represents the entire HTML page:

```javascript
console.log(document);                  // The entire document
console.log(document.title);            // Page title
console.log(document.URL);              // Current URL
console.log(document.body);             // The <body> element
console.log(document.documentElement);  // The <html> element
```

### 7.3 Selecting Elements

**By ID (returns a single element):**
```html
<h1 id="main-title">Hello World</h1>
```
```javascript
const title = document.getElementById("main-title");
console.log(title);  // <h1 id="main-title">Hello World</h1>
```

**By CSS selector — `querySelector` (returns FIRST match):**
```javascript
const title = document.querySelector("#main-title");      // by ID
const intro = document.querySelector(".intro-text");      // by class
const firstPara = document.querySelector("p");            // by tag
const navLink = document.querySelector("nav a.active");   // complex selector
```

**By CSS selector — `querySelectorAll` (returns ALL matches as a NodeList):**
```javascript
const allParagraphs = document.querySelectorAll("p");
const allButtons = document.querySelectorAll(".btn");
const navItems = document.querySelectorAll("nav li");

// Loop over them
allParagraphs.forEach(p => console.log(p.textContent));
```

**Other selection methods (older but still used):**
```javascript
document.getElementsByClassName("card");   // HTMLCollection by class
document.getElementsByTagName("div");      // HTMLCollection by tag name
```

> ✅ **Use `querySelector` and `querySelectorAll`** for everything — they use the CSS selectors you already know.

### 7.4 Navigating the DOM Tree

Once you have an element, you can navigate to its relatives:

```javascript
const list = document.querySelector("ul");

list.parentElement          // The element containing <ul>
list.children               // All direct child elements
list.firstElementChild      // First child element
list.lastElementChild       // Last child element
list.nextElementSibling     // The element right after <ul>
list.previousElementSibling // The element right before <ul>
```

---

### 📝 Chapter 7 Exercise

Create a simple HTML page with: a heading, 3 paragraphs (with a class of `content`), a button, and a `<ul>` with 4 list items. Use the browser console to:
1. Select the heading by ID and log it
2. Select all `.content` paragraphs with `querySelectorAll` and loop through them
3. Log the parent element of the `<ul>` and its first child

---

### 🔁 Chapter 7 Summary

- The **DOM** is the browser's live tree representation of your HTML
- `document` is the root — your entry point to everything on the page
- `querySelector(selector)` selects the **first** matching element
- `querySelectorAll(selector)` selects **all** matching elements (loop with `.forEach()`)
- Each element has `.parentElement`, `.children`, `.nextElementSibling` etc. for tree navigation

---

<a name="chapter-8"></a>
## Chapter 8 — DOM Manipulation in Depth

### 8.1 Reading and Changing Text Content

```html
<h1 id="title">Original Title</h1>
<p id="para">This has <strong>bold</strong> text.</p>
```

```javascript
const title = document.querySelector("#title");
const para = document.querySelector("#para");

// Read text
console.log(title.textContent);  // "Original Title"
console.log(para.textContent);   // "This has bold text." (strips HTML tags!)
console.log(para.innerHTML);     // "This has <strong>bold</strong> text." (includes HTML)

// Change text
title.textContent = "New Title";         // Safe — treats as plain text
para.innerHTML = "Updated <em>content</em>"; // Parses and renders HTML
```

> ⚠️ **Security warning:** Never set `innerHTML` with user-provided data — it can execute malicious scripts (XSS attack). For user data, always use `textContent`.

### 8.2 Changing Attributes

```html
<img id="hero-img" src="photo.jpg" alt="My photo">
<a id="link" href="https://example.com">Visit</a>
```

```javascript
const img = document.querySelector("#hero-img");
const link = document.querySelector("#link");

// Read attributes
console.log(img.src);          // "http://yoursite.com/photo.jpg"
console.log(img.getAttribute("alt"));  // "My photo"

// Change attributes
img.src = "new-photo.jpg";
img.alt = "Updated photo description";
link.href = "https://newsite.com";
link.setAttribute("target", "_blank");  // Open in new tab

// Remove an attribute
img.removeAttribute("alt");

// Check if attribute exists
console.log(img.hasAttribute("src"));  // true
```

### 8.3 Manipulating CSS Classes

This is the most important DOM skill — changing styles by toggling CSS classes:

```css
/* style.css */
.hidden { display: none; }
.highlight { background-color: yellow; font-weight: bold; }
.active { color: blue; border-bottom: 2px solid blue; }
```

```javascript
const element = document.querySelector("#my-element");

// Add a class
element.classList.add("highlight");

// Remove a class
element.classList.remove("hidden");

// Toggle (add if absent, remove if present — perfect for menus!)
element.classList.toggle("active");

// Check if class exists
console.log(element.classList.contains("highlight")); // true

// Add multiple classes
element.classList.add("card", "featured", "visible");
```

**Common pattern — show/hide:**
```javascript
const modal = document.querySelector("#modal");
const openBtn = document.querySelector("#open-modal");
const closeBtn = document.querySelector("#close-modal");

openBtn.addEventListener("click", () => modal.classList.remove("hidden"));
closeBtn.addEventListener("click", () => modal.classList.add("hidden"));
```

### 8.4 Changing Inline Styles (Use Sparingly)

```javascript
const box = document.querySelector(".box");

// Direct style property — uses camelCase
box.style.backgroundColor = "red";     // background-color → backgroundColor
box.style.fontSize = "24px";           // font-size → fontSize
box.style.marginTop = "20px";
box.style.display = "none";            // Hide element

// Read computed styles (including CSS from stylesheets)
const styles = getComputedStyle(box);
console.log(styles.width);             // "300px"
```

> ✅ Prefer changing **classes** over inline styles — it keeps your CSS in one place and is easier to maintain.

### 8.5 Creating and Inserting Elements

```javascript
// 1. Create a new element
const newParagraph = document.createElement("p");

// 2. Set its content
newParagraph.textContent = "This paragraph was created by JavaScript!";
newParagraph.classList.add("dynamic-content");

// 3. Insert it into the DOM
const container = document.querySelector("#container");
container.appendChild(newParagraph);         // Adds at the END

// Other insertion methods:
container.prepend(newParagraph);              // Adds at the START
container.insertBefore(newParagraph, container.firstChild); // Before first child

// insertAdjacentHTML — quick and flexible
container.insertAdjacentHTML("beforeend", "<li>New item</li>");
// Positions: "beforebegin", "afterbegin", "beforeend", "afterend"
```

**Building a list dynamically:**
```javascript
const fruits = ["Apple", "Banana", "Cherry", "Date"];
const ul = document.querySelector("#fruit-list");

fruits.forEach(fruit => {
  const li = document.createElement("li");
  li.textContent = fruit;
  ul.appendChild(li);
});
```

### 8.6 Removing Elements

```javascript
const element = document.querySelector(".to-remove");

element.remove();  // Modern — removes the element itself

// Older way (still seen in code):
element.parentElement.removeChild(element);
```

### 8.7 Reading Form Values

```html
<input type="text" id="name-input" placeholder="Your name">
<input type="checkbox" id="agree-checkbox">
<select id="country-select">
  <option value="uk">United Kingdom</option>
  <option value="us">United States</option>
</select>
```

```javascript
const nameInput = document.querySelector("#name-input");
const checkbox = document.querySelector("#agree-checkbox");
const select = document.querySelector("#country-select");

console.log(nameInput.value);     // Whatever the user typed
console.log(checkbox.checked);    // true or false
console.log(select.value);        // "uk" or "us"

// Set values programmatically
nameInput.value = "Alice";
checkbox.checked = true;
select.value = "us";
```

---

### 📝 Chapter 8 Exercises

1. Build a page with a `<p>` tag and two buttons: "Make Bold" and "Reset". Clicking "Make Bold" should add a CSS class that bolds the text. Clicking "Reset" should remove it.
2. Build a **dynamic to-do list**: an `<input>` + "Add" button. Each click should create a new `<li>` with the input text and append it to a `<ul>`. Clear the input after adding.
3. Build a "Dark Mode" toggle button that toggles a `dark-mode` class on the `<body>` element.

---

### 🔁 Chapter 8 Summary

- `element.textContent` for reading/setting safe plain text; `innerHTML` for HTML content (carefully!)
- `element.getAttribute()` / `element.setAttribute()` for reading/modifying HTML attributes
- **`element.classList.add/remove/toggle/contains()`** — the most common DOM skill
- **`document.createElement()`** + **`parent.appendChild()`** = building elements dynamically
- `element.remove()` to delete nodes
- Form values live in `.value` (inputs) and `.checked` (checkboxes)

---

<a name="chapter-9"></a>
## Chapter 9 — Events and Event Handling

### 9.1 What Are Events?

An **event** is something that happens in the browser — a user click, a keypress, a page load, a form submission. JavaScript can **listen** for these events and **react** to them.

### 9.2 addEventListener

The modern, best-practice way to handle events:

```javascript
const button = document.querySelector("#my-button");

button.addEventListener("click", function() {
  console.log("Button was clicked!");
});

// Arrow function version
button.addEventListener("click", () => {
  console.log("Button was clicked!");
});
```

**Syntax:** `element.addEventListener(eventType, callbackFunction)`

### 9.3 Common Event Types

```javascript
const btn = document.querySelector("button");
const input = document.querySelector("input");
const form = document.querySelector("form");

// Mouse events
btn.addEventListener("click", () => console.log("Clicked!"));
btn.addEventListener("dblclick", () => console.log("Double clicked!"));
btn.addEventListener("mouseenter", () => console.log("Mouse entered!"));
btn.addEventListener("mouseleave", () => console.log("Mouse left!"));

// Keyboard events
input.addEventListener("keydown", (e) => console.log("Key down:", e.key));
input.addEventListener("keyup", (e) => console.log("Key up:", e.key));
input.addEventListener("keypress", (e) => console.log("Key pressed:", e.key));

// Form events
input.addEventListener("focus", () => console.log("Input focused"));
input.addEventListener("blur", () => console.log("Input lost focus"));
input.addEventListener("input", (e) => console.log("Input value:", e.target.value));
input.addEventListener("change", (e) => console.log("Value changed to:", e.target.value));
form.addEventListener("submit", (e) => {
  e.preventDefault();  // ⚠️ CRITICAL — prevents page reload!
  console.log("Form submitted");
});

// Window / document events
window.addEventListener("load", () => console.log("Page fully loaded"));
document.addEventListener("DOMContentLoaded", () => console.log("DOM ready"));
window.addEventListener("scroll", () => console.log("User scrolled"));
window.addEventListener("resize", () => console.log("Window resized"));
```

### 9.4 The Event Object

Every event listener receives an **event object** containing information about what happened:

```javascript
document.addEventListener("click", (event) => {
  console.log(event.type);          // "click"
  console.log(event.target);        // The element that was clicked
  console.log(event.clientX);       // Mouse X position
  console.log(event.clientY);       // Mouse Y position
  console.log(event.timeStamp);     // When the event occurred
});

document.addEventListener("keydown", (event) => {
  console.log(event.key);           // "a", "Enter", "ArrowUp", etc.
  console.log(event.code);          // "KeyA", "Enter", "ArrowUp"
  console.log(event.shiftKey);      // true if Shift was held
  console.log(event.ctrlKey);       // true if Ctrl was held
  console.log(event.altKey);        // true if Alt was held
});
```

**`event.target` vs `event.currentTarget`:**
```javascript
const list = document.querySelector("ul");

list.addEventListener("click", (e) => {
  // e.target — the actual element clicked (could be an <li>)
  // e.currentTarget — the element with the listener (the <ul>)
  console.log("Clicked element:", e.target);
  console.log("Listener element:", e.currentTarget);
});
```

### 9.5 Preventing Default Behaviour

Many elements have built-in default behaviour — links navigate, forms submit, right-click opens a context menu. `event.preventDefault()` stops this:

```javascript
// Prevent link navigation
const link = document.querySelector("a");
link.addEventListener("click", (e) => {
  e.preventDefault();  // Don't navigate
  console.log("Link clicked but navigation prevented");
});

// Prevent form submission (page reload)
const form = document.querySelector("form");
form.addEventListener("submit", (e) => {
  e.preventDefault();  // Don't reload the page
  // Handle form data with JavaScript instead
});
```

### 9.6 Event Delegation

Instead of adding a listener to every list item, add **one listener to the parent**. This is especially useful for dynamically created elements:

```html
<ul id="todo-list">
  <li data-id="1">Buy groceries <button class="delete">✕</button></li>
  <li data-id="2">Walk the dog <button class="delete">✕</button></li>
  <li data-id="3">Write code <button class="delete">✕</button></li>
</ul>
```

```javascript
// ❌ Inefficient — adds a listener to every button
document.querySelectorAll(".delete").forEach(btn => {
  btn.addEventListener("click", () => btn.parentElement.remove());
});

// ✅ Efficient — one listener on the parent
const list = document.querySelector("#todo-list");

list.addEventListener("click", (e) => {
  if (e.target.classList.contains("delete")) {
    e.target.parentElement.remove();
  }
});
```

### 9.7 Removing Event Listeners

```javascript
function handleClick() {
  console.log("Clicked once!");
  button.removeEventListener("click", handleClick);  // Remove after first click
}

const button = document.querySelector("button");
button.addEventListener("click", handleClick);

// One-time event listener with { once: true } option
button.addEventListener("click", () => console.log("Only fires once!"), { once: true });
```

### 9.8 Real-World Examples

**Interactive counter:**
```html
<button id="dec">−</button>
<span id="count">0</span>
<button id="inc">+</button>
```

```javascript
let count = 0;
const countDisplay = document.querySelector("#count");

document.querySelector("#inc").addEventListener("click", () => {
  count++;
  countDisplay.textContent = count;
});

document.querySelector("#dec").addEventListener("click", () => {
  count--;
  countDisplay.textContent = count;
});
```

**Live character counter:**
```html
<textarea id="message" maxlength="280"></textarea>
<p><span id="char-count">0</span>/280 characters</p>
```

```javascript
const textarea = document.querySelector("#message");
const counter = document.querySelector("#char-count");

textarea.addEventListener("input", () => {
  counter.textContent = textarea.value.length;
});
```

---

### 📝 Chapter 9 Exercises

1. Build a **click counter** — a button that displays how many times it's been clicked.
2. Build a **colour changer** — clicking a button cycles the page background through 5 different colours.
3. Build a **keyboard event logger** — on any keypress, display the pressed key in a `<p>` element.
4. Build a **to-do list** using event delegation. Each item should have a delete button. New items are added via a form. Use `e.preventDefault()` on form submit.

---

### 🔁 Chapter 9 Summary

- `element.addEventListener(type, callback)` is the standard way to handle events
- The **event object** (`e`) gives you information about what happened (target, key, position...)
- `e.preventDefault()` stops default browser behaviour (navigation, form submission)
- **Event delegation** — listen on a parent, check `e.target` inside — is more efficient than many individual listeners
- Common events: `click`, `input`, `submit`, `keydown`, `DOMContentLoaded`, `scroll`

---

<a name="chapter-10"></a>
## Chapter 10 — Basic Form Validation

### 10.1 Why Validate with JavaScript?

HTML has some built-in validation (`required`, `type="email"`, `minlength`), but JavaScript lets you:
- Show **custom error messages** in specific places
- **Validate complex rules** (e.g., passwords must match)
- **Style** invalid fields the way you want
- Prevent submission only after **all checks pass**

> ⚠️ **Important:** Client-side validation is for user experience only. Always also validate on the server — JavaScript in the browser can always be bypassed.

### 10.2 Setting Up a Validation Structure

```html
<form id="signup-form">
  <div class="form-group">
    <label for="username">Username</label>
    <input type="text" id="username" name="username">
    <span class="error-message" id="username-error"></span>
  </div>

  <div class="form-group">
    <label for="email">Email</label>
    <input type="email" id="email" name="email">
    <span class="error-message" id="email-error"></span>
  </div>

  <div class="form-group">
    <label for="password">Password</label>
    <input type="password" id="password" name="password">
    <span class="error-message" id="password-error"></span>
  </div>

  <div class="form-group">
    <label for="confirm-password">Confirm Password</label>
    <input type="password" id="confirm-password" name="confirm-password">
    <span class="error-message" id="confirm-error"></span>
  </div>

  <button type="submit">Create Account</button>
</form>
```

```css
.error-message {
  color: red;
  font-size: 0.85rem;
  display: block;
  margin-top: 4px;
}

.input-error {
  border: 2px solid red;
}

.input-success {
  border: 2px solid green;
}
```

### 10.3 Writing the Validation Logic

```javascript
const form = document.querySelector("#signup-form");

// Helper: show error for a field
function showError(inputId, errorId, message) {
  const input = document.querySelector(`#${inputId}`);
  const error = document.querySelector(`#${errorId}`);
  input.classList.remove("input-success");
  input.classList.add("input-error");
  error.textContent = message;
}

// Helper: show success for a field
function showSuccess(inputId, errorId) {
  const input = document.querySelector(`#${inputId}`);
  const error = document.querySelector(`#${errorId}`);
  input.classList.remove("input-error");
  input.classList.add("input-success");
  error.textContent = "";
}

// Validate username
function validateUsername() {
  const username = document.querySelector("#username").value.trim();

  if (username === "") {
    showError("username", "username-error", "Username is required");
    return false;
  }
  if (username.length < 3) {
    showError("username", "username-error", "Username must be at least 3 characters");
    return false;
  }
  if (username.length > 20) {
    showError("username", "username-error", "Username must be 20 characters or fewer");
    return false;
  }
  showSuccess("username", "username-error");
  return true;
}

// Validate email
function validateEmail() {
  const email = document.querySelector("#email").value.trim();
  // Simple regex for email format
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  if (email === "") {
    showError("email", "email-error", "Email is required");
    return false;
  }
  if (!emailRegex.test(email)) {
    showError("email", "email-error", "Please enter a valid email address");
    return false;
  }
  showSuccess("email", "email-error");
  return true;
}

// Validate password
function validatePassword() {
  const password = document.querySelector("#password").value;

  if (password === "") {
    showError("password", "password-error", "Password is required");
    return false;
  }
  if (password.length < 8) {
    showError("password", "password-error", "Password must be at least 8 characters");
    return false;
  }
  // Check for at least one number
  if (!/\d/.test(password)) {
    showError("password", "password-error", "Password must contain at least one number");
    return false;
  }
  showSuccess("password", "password-error");
  return true;
}

// Validate password confirmation
function validateConfirm() {
  const password = document.querySelector("#password").value;
  const confirm = document.querySelector("#confirm-password").value;

  if (confirm === "") {
    showError("confirm-password", "confirm-error", "Please confirm your password");
    return false;
  }
  if (password !== confirm) {
    showError("confirm-password", "confirm-error", "Passwords do not match");
    return false;
  }
  showSuccess("confirm-password", "confirm-error");
  return true;
}

// Run all validations on submit
form.addEventListener("submit", (e) => {
  e.preventDefault();

  const isUsernameValid = validateUsername();
  const isEmailValid = validateEmail();
  const isPasswordValid = validatePassword();
  const isConfirmValid = validateConfirm();

  if (isUsernameValid && isEmailValid && isPasswordValid && isConfirmValid) {
    console.log("Form is valid! Ready to submit to server.");
    // Here you'd normally send data to a server
    form.reset();
  }
});

// Real-time validation as user types (optional but great UX)
document.querySelector("#username").addEventListener("blur", validateUsername);
document.querySelector("#email").addEventListener("blur", validateEmail);
document.querySelector("#password").addEventListener("blur", validatePassword);
document.querySelector("#confirm-password").addEventListener("blur", validateConfirm);
```

### 10.4 A Note on Regular Expressions

A **regular expression (regex)** is a pattern for matching text. In validation, they're used to check formats:

```javascript
// Email pattern
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
emailRegex.test("user@example.com");  // true
emailRegex.test("not-an-email");      // false

// Digits only
/^\d+$/.test("12345");  // true
/^\d+$/.test("123a5");  // false

// Letters only
/^[a-zA-Z]+$/.test("Hello");  // true
/^[a-zA-Z]+$/.test("Hello1"); // false

// At least one uppercase letter
/[A-Z]/.test("helloWorld");  // true
/[A-Z]/.test("helloworld");  // false

// Phone number (basic)
/^\d{10,15}$/.test("0123456789");  // true
```

---

### 📝 Chapter 10 Exercises

1. Build the full signup form validation from this chapter and test it in the browser.
2. Add a **password strength indicator** (weak / medium / strong) that updates in real-time as the user types. Base strength on: 8+ chars = weak, 8+ chars + number = medium, 8+ chars + number + uppercase = strong.
3. Add validation to a **search bar** that shows an error if the user submits an empty search or a query shorter than 2 characters.

---

### 🔁 Chapter 10 Summary

- Always use `e.preventDefault()` to stop form submission and handle validation first
- Use helper functions like `showError()` and `showSuccess()` to keep code DRY
- Validate on `submit` for completeness, and on `blur` (focus lost) for real-time feedback
- **Regular expressions** are powerful tools for format validation (email, phone, passwords)
- Client-side validation improves UX — but server-side validation is the real security layer

---

<a name="chapter-11"></a>
## Chapter 11 — Introduction to Asynchronous JavaScript

### 11.1 Synchronous vs. Asynchronous

By default, JavaScript runs **synchronously** — one line at a time, in order:

```javascript
console.log("Step 1");
console.log("Step 2");
console.log("Step 3");
// Always prints in order: 1, 2, 3
```

But some tasks take **time** — fetching data from a server, reading a file, waiting for a timer. If JavaScript waited for these, your entire page would freeze.

The solution: **asynchronous code** — start a task, continue with other things, come back when the task is done.

### 11.2 setTimeout and setInterval

The simplest async tools:

```javascript
// setTimeout — runs a function ONCE after a delay (milliseconds)
console.log("Before timeout");

setTimeout(() => {
  console.log("This runs after 2 seconds!");
}, 2000);

console.log("After timeout setup");

// Output:
// "Before timeout setup"
// "After timeout setup"
// (2 second pause)
// "This runs after 2 seconds!"
```

```javascript
// setInterval — runs a function REPEATEDLY at an interval
let count = 0;
const interval = setInterval(() => {
  count++;
  console.log("Count:", count);
  if (count >= 5) {
    clearInterval(interval);  // Stop the interval
    console.log("Done!");
  }
}, 1000);  // Every 1 second
```

### 11.3 The Fetch API

The most important async operation: **fetching data from a server or API**.

```javascript
// fetch() returns a Promise
fetch("https://api.example.com/users")
  .then(response => response.json())   // Parse the response as JSON
  .then(data => console.log(data))     // Use the data
  .catch(error => console.error("Error:", error)); // Handle errors
```

### 11.4 Promises

A **Promise** is an object that represents a value that will be available in the future — it's either:
- **Pending** — task is still running
- **Fulfilled** — task succeeded (`.then()`)
- **Rejected** — task failed (`.catch()`)

```javascript
const myPromise = new Promise((resolve, reject) => {
  // Simulate an async task
  setTimeout(() => {
    const success = true;
    if (success) {
      resolve("Data loaded successfully!");
    } else {
      reject("Something went wrong.");
    }
  }, 1000);
});

myPromise
  .then(result => console.log(result))   // "Data loaded successfully!"
  .catch(error => console.error(error))
  .finally(() => console.log("Done (success or fail)"));
```

### 11.5 `async` / `await` — The Modern Way

`async/await` makes async code look and read like synchronous code:

```javascript
// Instead of .then() chains, use async/await

async function loadUser(userId) {
  try {
    const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
    const user = await response.json();
    console.log(user.name);  // e.g., "Leanne Graham"
    return user;
  } catch (error) {
    console.error("Failed to load user:", error);
  }
}

loadUser(1);
```

**Rules of `async/await`:**
- A function marked `async` always returns a Promise
- You can only use `await` inside an `async` function
- `await` pauses execution until the Promise resolves
- Always wrap `await` calls in `try/catch` to handle errors

### 11.6 Real Example — Fetching and Displaying Data

```html
<button id="load-btn">Load User</button>
<div id="user-card"></div>
```

```javascript
const loadBtn = document.querySelector("#load-btn");
const userCard = document.querySelector("#user-card");

loadBtn.addEventListener("click", async () => {
  // Show loading state
  userCard.innerHTML = "<p>Loading...</p>";
  loadBtn.disabled = true;

  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
    
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    
    const user = await response.json();
    
    // Display the data in the DOM
    userCard.innerHTML = `
      <h2>${user.name}</h2>
      <p>Email: ${user.email}</p>
      <p>Phone: ${user.phone}</p>
      <p>Website: ${user.website}</p>
    `;
  } catch (error) {
    userCard.innerHTML = `<p class="error">Failed to load user: ${error.message}</p>`;
  } finally {
    loadBtn.disabled = false;
  }
});
```

> 💡 **Try it:** `https://jsonplaceholder.typicode.com` is a free fake REST API — perfect for practising `fetch`.

---

### 📝 Chapter 11 Exercises

1. Use `setTimeout` to show a "Welcome!" message 3 seconds after the page loads.
2. Build a stopwatch using `setInterval` — a start/stop button and a display that counts up in seconds.
3. Fetch data from `https://jsonplaceholder.typicode.com/posts/1` and display the title and body in the DOM.
4. Fetch a list of 10 users from `/users` and display each user's name in a `<ul>`.

---

### 🔁 Chapter 11 Summary

- JavaScript is **single-threaded** — async patterns prevent blocking the page
- `setTimeout(fn, ms)` delays a function; `setInterval(fn, ms)` repeats it
- **Promises** represent future values — handle with `.then()/.catch()` or `async/await`
- `async/await` makes asynchronous code readable and maintainable
- The **Fetch API** is the standard way to request data from servers
- Always wrap `await` in `try/catch` and show loading/error states in the UI

---

<a name="chapter-12"></a>
## Chapter 12 — Writing Clean and Maintainable JavaScript

### 12.1 Why Code Quality Matters

Code is read far more than it's written. Clean code:
- Is easier to debug when something breaks
- Is easier for others (and future you) to understand
- Is easier to extend and modify
- Contains fewer bugs

### 12.2 Use Meaningful Names

```javascript
// ❌ Unclear names
let x = 25;
let arr = ["Alice", "Bob", "Charlie"];
function fn(a, b) { return a + b; }

// ✅ Clear, descriptive names
let userAge = 25;
let activeUsers = ["Alice", "Bob", "Charlie"];
function calculateTotal(price, quantity) { return price * quantity; }
```

**Naming conventions:**
```javascript
const MAX_RETRIES = 3;        // SCREAMING_SNAKE_CASE for constants
let userName = "Alice";       // camelCase for variables and functions
class UserAccount {}          // PascalCase for classes
```

### 12.3 Keep Functions Small and Focused

Each function should do **one thing only**:

```javascript
// ❌ One giant function doing everything
function handleFormSubmit(e) {
  e.preventDefault();
  const name = document.querySelector("#name").value;
  const email = document.querySelector("#email").value;
  if (name === "") { /* show error */ }
  if (!email.includes("@")) { /* show error */ }
  fetch("/api/users", { method: "POST", body: JSON.stringify({ name, email }) });
  document.querySelector("#form").reset();
  document.querySelector("#success").classList.remove("hidden");
}

// ✅ Separated concerns
function getFormData() {
  return {
    name: document.querySelector("#name").value.trim(),
    email: document.querySelector("#email").value.trim()
  };
}

function validateFormData({ name, email }) {
  if (!name) return { valid: false, error: "Name is required" };
  if (!email.includes("@")) return { valid: false, error: "Invalid email" };
  return { valid: true };
}

async function submitUser(data) {
  const response = await fetch("/api/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data)
  });
  return response.json();
}

function showSuccess() {
  document.querySelector("#form").reset();
  document.querySelector("#success").classList.remove("hidden");
}

async function handleFormSubmit(e) {
  e.preventDefault();
  const data = getFormData();
  const validation = validateFormData(data);
  if (!validation.valid) { return showError(validation.error); }
  await submitUser(data);
  showSuccess();
}
```

### 12.4 Avoid Magic Numbers and Strings

```javascript
// ❌ Magic numbers — what do these mean?
if (password.length < 8) { ... }
if (score > 90) { ... }

// ✅ Named constants
const MIN_PASSWORD_LENGTH = 8;
const PASSING_GRADE_THRESHOLD = 90;

if (password.length < MIN_PASSWORD_LENGTH) { ... }
if (score > PASSING_GRADE_THRESHOLD) { ... }
```

### 12.5 Handle Errors Gracefully

```javascript
// ❌ Ignoring errors
async function loadData() {
  const response = await fetch("/api/data");
  const data = await response.json();
  renderData(data);
}

// ✅ Handling errors with user feedback
async function loadData() {
  const loader = document.querySelector("#loader");
  const errorMsg = document.querySelector("#error");

  loader.classList.remove("hidden");
  errorMsg.classList.add("hidden");

  try {
    const response = await fetch("/api/data");
    if (!response.ok) throw new Error(`Server error: ${response.status}`);
    const data = await response.json();
    renderData(data);
  } catch (error) {
    console.error(error);
    errorMsg.textContent = "Failed to load data. Please try again.";
    errorMsg.classList.remove("hidden");
  } finally {
    loader.classList.add("hidden");
  }
}
```

### 12.6 DRY Principle (Don't Repeat Yourself)

```javascript
// ❌ Repeated code
document.querySelector("#btn-1").addEventListener("click", () => {
  document.querySelector("#section-1").classList.toggle("active");
  document.querySelector("#btn-1").classList.toggle("active");
});
document.querySelector("#btn-2").addEventListener("click", () => {
  document.querySelector("#section-2").classList.toggle("active");
  document.querySelector("#btn-2").classList.toggle("active");
});

// ✅ DRY — use a loop and data attributes
const tabs = document.querySelectorAll("[data-tab-btn]");
tabs.forEach(btn => {
  btn.addEventListener("click", () => {
    const targetId = btn.dataset.tabBtn;
    document.querySelector(`#${targetId}`).classList.toggle("active");
    btn.classList.toggle("active");
  });
});
```

### 12.7 Code Organisation

Structure your JavaScript file logically:

```javascript
// ─────────────────────────────────────────
// 1. Constants and configuration
// ─────────────────────────────────────────
const API_URL = "https://api.example.com";
const MAX_ITEMS = 10;

// ─────────────────────────────────────────
// 2. DOM element references
// ─────────────────────────────────────────
const form = document.querySelector("#main-form");
const itemList = document.querySelector("#item-list");
const errorDisplay = document.querySelector("#error-msg");

// ─────────────────────────────────────────
// 3. State
// ─────────────────────────────────────────
let items = [];
let currentPage = 1;

// ─────────────────────────────────────────
// 4. Utility / helper functions
// ─────────────────────────────────────────
function formatDate(dateStr) {
  return new Date(dateStr).toLocaleDateString("en-GB");
}

function showError(message) {
  errorDisplay.textContent = message;
  errorDisplay.classList.remove("hidden");
}

// ─────────────────────────────────────────
// 5. Render / UI update functions
// ─────────────────────────────────────────
function renderItems(items) {
  itemList.innerHTML = "";
  items.forEach(item => {
    const li = document.createElement("li");
    li.textContent = item.name;
    itemList.appendChild(li);
  });
}

// ─────────────────────────────────────────
// 6. Data / API functions
// ─────────────────────────────────────────
async function fetchItems() {
  const response = await fetch(`${API_URL}/items`);
  return response.json();
}

// ─────────────────────────────────────────
// 7. Event listeners — always at the bottom
// ─────────────────────────────────────────
form.addEventListener("submit", handleSubmit);
document.addEventListener("DOMContentLoaded", init);

// ─────────────────────────────────────────
// 8. Initialisation
// ─────────────────────────────────────────
async function init() {
  items = await fetchItems();
  renderItems(items);
}
```

### 12.8 Common Beginner Mistakes to Avoid

```javascript
// ❌ Using var
var count = 0;
// ✅ Use const/let
const count = 0;

// ❌ Global variables everywhere
count = 0;  // No declaration — becomes an accidental global!
// ✅ Always declare variables
let count = 0;

// ❌ Selecting the same element multiple times
document.querySelector("#btn").textContent = "Click";
document.querySelector("#btn").classList.add("active");
// ✅ Store in a variable
const btn = document.querySelector("#btn");
btn.textContent = "Click";
btn.classList.add("active");

// ❌ Not using strict equality
if (x == "5") { ... }
// ✅ Always use strict equality
if (x === "5") { ... }

// ❌ Putting scripts in <head> without defer
<head><script src="script.js"></script></head>
// ✅ Before </body> OR use defer attribute
<script src="script.js" defer></script>
```

---

### 📝 Chapter 12 Exercises

1. Take any code you wrote in an earlier exercise and refactor it: extract functions, add meaningful names, and remove magic numbers.
2. Build a simple **module pattern**: create an object called `todoApp` that contains your state (`tasks`), your render function, and your event handling — all organised inside one object.

---

### 🔁 Chapter 12 Summary

- **Meaningful names** make code self-documenting
- **Small, single-purpose functions** are easier to test and debug
- **Named constants** replace magic numbers and strings
- **DRY** — identify repeated code and extract it into reusable functions
- **Error handling** with `try/catch` and user feedback is non-negotiable
- **Organisation** — constants → DOM references → state → utilities → renderers → API → event listeners → init

---

<a name="chapter-13"></a>
## Chapter 13 — Capstone Project: Interactive Task Manager

This project combines everything from this mini-book — and integrates HTML and CSS from the earlier books. Build it step by step.

### Project Goal

Build a fully functional **Task Manager** app with:
- Add tasks via a form
- Display tasks in a list
- Mark tasks as complete (toggle)
- Delete tasks
- Filter tasks (All / Active / Completed)
- Persist tasks in `localStorage` (bonus)
- Live task count display

---

### 13.1 HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Task Manager</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="app">
    <header class="app-header">
      <h1>Task Manager</h1>
      <p id="task-summary">0 tasks remaining</p>
    </header>

    <form id="task-form" class="task-form">
      <input
        type="text"
        id="task-input"
        placeholder="What needs to be done?"
        autocomplete="off"
      >
      <button type="submit">Add Task</button>
    </form>

    <div class="filters">
      <button class="filter-btn active" data-filter="all">All</button>
      <button class="filter-btn" data-filter="active">Active</button>
      <button class="filter-btn" data-filter="completed">Completed</button>
    </div>

    <ul id="task-list" class="task-list"></ul>

    <div id="empty-state" class="empty-state">
      <p>No tasks yet! Add one above.</p>
    </div>
  </main>

  <script src="app.js"></script>
</body>
</html>
```

### 13.2 CSS Styling

```css
/* style.css */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Segoe UI', Tahoma, sans-serif;
  background: #f0f2f5;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding: 40px 16px;
}

.app {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 24px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 520px;
  height: fit-content;
  overflow: hidden;
}

.app-header {
  background: #6366f1;
  color: white;
  padding: 28px 24px 20px;
}

.app-header h1 { font-size: 1.6rem; margin-bottom: 4px; }
.app-header p { opacity: 0.8; font-size: 0.9rem; }

.task-form {
  display: flex;
  gap: 8px;
  padding: 20px 24px;
  border-bottom: 1px solid #e5e7eb;
}

.task-form input {
  flex: 1;
  padding: 10px 14px;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 0.2s;
}

.task-form input:focus { border-color: #6366f1; }

.task-form button {
  padding: 10px 18px;
  background: #6366f1;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.95rem;
  transition: background 0.2s;
}

.task-form button:hover { background: #4f46e5; }

.filters {
  display: flex;
  gap: 4px;
  padding: 12px 24px;
  border-bottom: 1px solid #e5e7eb;
}

.filter-btn {
  padding: 6px 14px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  background: transparent;
  font-size: 0.85rem;
  color: #6b7280;
  transition: all 0.2s;
}

.filter-btn.active, .filter-btn:hover {
  background: #eef2ff;
  color: #6366f1;
  font-weight: 600;
}

.task-list { list-style: none; padding: 8px 0; min-height: 20px; }

.task-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 24px;
  border-bottom: 1px solid #f3f4f6;
  transition: background 0.15s;
}

.task-item:hover { background: #f9fafb; }

.task-item input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
  accent-color: #6366f1;
}

.task-item .task-text {
  flex: 1;
  font-size: 0.95rem;
  color: #1f2937;
  transition: all 0.2s;
}

.task-item.completed .task-text {
  text-decoration: line-through;
  color: #9ca3af;
}

.task-item .delete-btn {
  background: none;
  border: none;
  cursor: pointer;
  color: #d1d5db;
  font-size: 1.1rem;
  padding: 2px 6px;
  border-radius: 4px;
  transition: color 0.2s;
  opacity: 0;
}

.task-item:hover .delete-btn { opacity: 1; }
.task-item .delete-btn:hover { color: #ef4444; }

.empty-state {
  text-align: center;
  padding: 40px;
  color: #9ca3af;
  display: none;
}

.empty-state.visible { display: block; }
```

### 13.3 JavaScript — The Full Application

```javascript
// app.js

// ─── Constants ──────────────────────────────────────
const STORAGE_KEY = "taskmanager-tasks";

// ─── DOM References ──────────────────────────────────
const form = document.querySelector("#task-form");
const taskInput = document.querySelector("#task-input");
const taskList = document.querySelector("#task-list");
const summary = document.querySelector("#task-summary");
const emptyState = document.querySelector("#empty-state");
const filterBtns = document.querySelectorAll(".filter-btn");

// ─── State ───────────────────────────────────────────
let tasks = loadTasksFromStorage();
let currentFilter = "all";

// ─── Storage ─────────────────────────────────────────
function loadTasksFromStorage() {
  const stored = localStorage.getItem(STORAGE_KEY);
  return stored ? JSON.parse(stored) : [];
}

function saveTasksToStorage() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
}

// ─── Task Logic ──────────────────────────────────────
function createTask(text) {
  return {
    id: Date.now().toString(),
    text: text,
    completed: false,
    createdAt: new Date().toISOString()
  };
}

function addTask(text) {
  const task = createTask(text);
  tasks.push(task);
  saveTasksToStorage();
  render();
}

function deleteTask(id) {
  tasks = tasks.filter(task => task.id !== id);
  saveTasksToStorage();
  render();
}

function toggleTask(id) {
  tasks = tasks.map(task =>
    task.id === id ? { ...task, completed: !task.completed } : task
  );
  saveTasksToStorage();
  render();
}

// ─── Filtering ───────────────────────────────────────
function getFilteredTasks() {
  switch (currentFilter) {
    case "active":    return tasks.filter(t => !t.completed);
    case "completed": return tasks.filter(t => t.completed);
    default:          return tasks;
  }
}

// ─── Rendering ───────────────────────────────────────
function renderTask(task) {
  const li = document.createElement("li");
  li.classList.add("task-item");
  if (task.completed) li.classList.add("completed");
  li.dataset.id = task.id;

  li.innerHTML = `
    <input type="checkbox" ${task.completed ? "checked" : ""}>
    <span class="task-text">${escapeHtml(task.text)}</span>
    <button class="delete-btn" title="Delete task">✕</button>
  `;

  return li;
}

function render() {
  const filtered = getFilteredTasks();

  taskList.innerHTML = "";
  filtered.forEach(task => {
    taskList.appendChild(renderTask(task));
  });

  // Update summary
  const activeCount = tasks.filter(t => !t.completed).length;
  summary.textContent = `${activeCount} task${activeCount !== 1 ? "s" : ""} remaining`;

  // Show/hide empty state
  emptyState.classList.toggle("visible", filtered.length === 0);
}

// ─── Security Helper ─────────────────────────────────
function escapeHtml(text) {
  const div = document.createElement("div");
  div.textContent = text;
  return div.innerHTML;
}

// ─── Event Listeners ─────────────────────────────────
form.addEventListener("submit", (e) => {
  e.preventDefault();
  const text = taskInput.value.trim();
  if (text === "") return;
  addTask(text);
  taskInput.value = "";
  taskInput.focus();
});

// Event delegation for task list
taskList.addEventListener("click", (e) => {
  const taskItem = e.target.closest(".task-item");
  if (!taskItem) return;
  const id = taskItem.dataset.id;

  if (e.target.type === "checkbox") {
    toggleTask(id);
  } else if (e.target.classList.contains("delete-btn")) {
    deleteTask(id);
  }
});

// Filter buttons
filterBtns.forEach(btn => {
  btn.addEventListener("click", () => {
    filterBtns.forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    currentFilter = btn.dataset.filter;
    render();
  });
});

// ─── Initialise ──────────────────────────────────────
render();
```

### What This Project Demonstrates

| Concept | Where used |
|---|---|
| Variables & data types | Task objects, state variables |
| Arrays & objects | `tasks` array, task objects with `.map()`, `.filter()` |
| Functions | `createTask()`, `addTask()`, `render()`, etc. |
| DOM manipulation | Creating/removing `<li>` elements |
| Events | Form submit, click delegation |
| Form handling | `e.preventDefault()`, `.value.trim()` |
| Async-ready patterns | `localStorage` (synchronous, but same principle) |
| Clean code | Separation of concerns, DRY, named functions |

---

<a name="global-recap"></a>

---

# 🎓 Global Series Recap — What You Can Now Do

Congratulations on completing all **four mini-books** of the Web Development Crash Course! Let's recap the full journey.

---

## 📗 Mini-Book 1 — HTML (Structure)

You can now:
- ✅ Write valid, well-structured HTML5 documents
- ✅ Use semantic elements (`header`, `nav`, `main`, `article`, `section`, `footer`)
- ✅ Build forms with diverse input types and proper labels
- ✅ Create accessible, meaningful content hierarchies
- ✅ Embed images, links, media, and tables

---

## 📘 Mini-Book 2 — CSS (Presentation)

You can now:
- ✅ Apply styles with selectors, properties, and values confidently
- ✅ Understand and use the CSS box model
- ✅ Build complex layouts with **Flexbox** and **CSS Grid**
- ✅ Use `position` for precise element placement
- ✅ Create animations and smooth transitions
- ✅ Write maintainable CSS using custom properties and BEM

---

## 📙 Mini-Book 3 — Web Design & Responsive Design

You can now:
- ✅ Apply visual hierarchy, contrast, and spacing in layouts
- ✅ Pair fonts and choose accessible colour palettes
- ✅ Build layouts using the **mobile-first** approach
- ✅ Write `@media` queries for multiple screen sizes
- ✅ Design with accessibility and usability in mind
- ✅ Avoid common design anti-patterns

---

## 📕 Mini-Book 4 — JavaScript & DOM (Behaviour)

You can now:
- ✅ Write clean JavaScript with variables, functions, loops, and conditions
- ✅ Work with arrays and objects using modern syntax and methods
- ✅ Select, read, modify, create, and delete DOM elements
- ✅ Handle user events (clicks, keyboard, form submit, scroll)
- ✅ Validate forms and show user-friendly error messages
- ✅ Use `async/await` and `fetch` to load external data
- ✅ Write organised, maintainable, DRY JavaScript

---

## 🏗️ What You Can Build Right Now

Combining all four books, you're equipped to build:

| Project Type | Technologies Used |
|---|---|
| Personal portfolio website | HTML + CSS + JS (smooth scroll, animations) |
| Blog with posts layout | HTML semantics + CSS Grid + responsive design |
| Contact form with validation | HTML forms + CSS + JS validation |
| Interactive to-do / task app | Full DOM manipulation + events + localStorage |
| Weather or news widget | Fetch API + async/await + DOM rendering |
| Responsive business landing page | HTML + Flexbox/Grid + media queries |
| Image gallery with lightbox | CSS transitions + JS DOM + events |
| Quiz application | JS logic + DOM manipulation + events |

---

## 🗺️ Your Next Learning Steps

This crash course has given you a solid, complete foundation. Here's where to go next:

### Immediate Practice
- Build 3–5 projects from scratch, no tutorials
- Contribute to open source or rebuild a site you like

### Deepen Your JavaScript
- **ES Modules** — organising JS across multiple files
- **Classes** and object-oriented patterns
- **Closures** and advanced function concepts
- **TypeScript** — typed JavaScript for larger projects

### Frontend Frameworks
- **React** (most popular), **Vue** (beginner-friendly), or **Svelte** (elegant and fast)

### Tooling
- **npm** and **Node.js** — JavaScript on the server and build tools
- **Vite** or **Webpack** — module bundlers
- **Git & GitHub** — version control (essential)

### CSS Advancement
- **CSS custom properties** in depth
- **Sass/SCSS** — CSS with variables, nesting, mixins
- **Tailwind CSS** — utility-first CSS framework

### Backend Basics
- **Node.js + Express** — build APIs with JavaScript
- **Databases** — SQL (PostgreSQL, SQLite) or NoSQL (MongoDB)

---

## 💡 Final Advice

> **Build things. Break things. Fix things.**

The best way to learn web development is to make real projects, encounter real problems, and search for real solutions. Every developer spends time on [MDN Web Docs](https://developer.mozilla.org), Stack Overflow, and reading documentation — that's not a sign of weakness, it's the job.

You now have everything you need to start building. **Go make something great.**

---

*Web Development Crash Course — Mini-Book Series*
*Books: HTML · CSS · Web Design & Responsive · JavaScript & DOM*

---
