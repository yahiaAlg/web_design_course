# JavaScript Fundamentals: A Complete Beginner's Tutorial

> **Who is this for?** Someone who knows basic HTML/CSS and wants to learn JavaScript from scratch — or someone who has dabbled but wants a solid, logical foundation. Every topic builds on the last. By the end, you'll understand the core language deeply enough to build real things.

---

## Table of Contents

1. [Syntax — How JavaScript Is Written](#1-syntax)
2. [Variables — `var`, `let`, `const`](#2-variables)
3. [Data Types](#3-data-types)
4. [Operators](#4-operators)
5. [Conditionals — `if`, `else`, `switch`](#5-conditionals)
6. [Loops](#6-loops)
7. [Strings](#7-strings)
8. [Numbers](#8-numbers)
9. [Dates](#9-dates)
10. [Arrays](#10-arrays)
11. [Sets](#11-sets)
12. [Objects](#12-objects)
13. [Maps](#13-maps)
14. [Functions](#14-functions)
15. [Scope](#15-scope)
16. [Math](#16-math)
17. [Error Handling](#17-error-handling)
18. [Quick Reference Cheat Sheet](#18-quick-reference-cheat-sheet)

---

## 1. Syntax

Syntax is the set of rules that define how JavaScript must be written. Break them and the code won't run.

### Statements

A **statement** is one complete instruction. Statements end with a semicolon `;` (technically optional in many cases, but always a good habit):

```javascript
let name = "Alice";     // variable declaration statement
console.log(name);      // function call statement
```

### Case Sensitivity

JavaScript is **case-sensitive**. `name`, `Name`, and `NAME` are three completely different things:

```javascript
let color = "blue";
let Color = "red";
console.log(color); // "blue"
console.log(Color); // "red"
```

### Comments

```javascript
// This is a single-line comment

/*
  This is a
  multi-line comment
*/
```

Comments are ignored by JavaScript. Use them to explain *why*, not *what* — the code already shows what.

### Whitespace

JavaScript ignores extra whitespace. These are identical:

```javascript
let x=1+2;
let x = 1 + 2;  // More readable — always prefer this
```

### Code Blocks

Curly braces `{}` group statements into a **block**. Blocks are used everywhere — in `if` statements, loops, functions, etc.:

```javascript
if (true) {
  // This is a block
  let x = 1;
  console.log(x);
}
```

### Where JavaScript Lives

```html
<!-- Inline in HTML (avoid for anything more than one line) -->
<button onclick="alert('Hello')">Click</button>

<!-- In a <script> tag -->
<script>
  console.log("Hello");
</script>

<!-- Best: external file linked at end of <body> -->
<script src="app.js"></script>
```

> **💡 Tip:** Always put `<script>` tags at the **end** of `<body>`, or use the `defer` attribute. This ensures the HTML is loaded before your JavaScript tries to interact with it.

---

## 2. Variables

Variables are named containers that store values.

### The Three Declaration Keywords

```javascript
var   name = "Alice"; // Old way — avoid in modern code
let   age  = 25;      // Modern — can be reassigned
const PI   = 3.14;    // Modern — cannot be reassigned
```

### `let` — Reassignable

```javascript
let score = 0;
score = 10;    // ✅ Allowed
score = 20;    // ✅ Allowed
```

### `const` — Immutable Binding

```javascript
const MAX_SIZE = 100;
MAX_SIZE = 200; // ❌ TypeError: Assignment to constant variable

// BUT: const objects and arrays can still be mutated (their contents can change)
const user = { name: "Alice" };
user.name = "Bob";  // ✅ This works — you're changing the object, not the binding
user = {};          // ❌ This fails — you can't reassign the variable itself
```

### `var` — Why to Avoid It

`var` has confusing scoping rules (function-scoped, not block-scoped) and allows re-declaration. Modern JavaScript uses `let` and `const` exclusively:

```javascript
// var leaks out of blocks
if (true) {
  var x = 5;
}
console.log(x); // 5 — oops, x escaped the if block

// let stays in its block
if (true) {
  let y = 5;
}
console.log(y); // ReferenceError — y doesn't exist here
```

### The Rules of Good Variable Naming

```javascript
// ✅ Good: camelCase, descriptive names
let userName = "Alice";
let itemCount = 42;
let isLoggedIn = true;

// ❌ Bad: vague, abbreviated
let u = "Alice";
let n = 42;
let x2 = true;

// Constants: UPPER_SNAKE_CASE
const MAX_RETRIES = 3;
const API_URL = "https://api.example.com";
```

> **💡 Rule of thumb:** Use `const` by default. Switch to `let` only when you know the value needs to change. Never use `var`.

---

## 3. Data Types

JavaScript has **8 data types**. The first 7 are primitives (simple values), and the last is an object type.

### Primitive Types

```javascript
// 1. String — text
let name = "Alice";
let greeting = 'Hello';
let template = `Hi, ${name}`; // template literal

// 2. Number — integers and decimals
let age  = 25;
let price = 9.99;
let negative = -42;

// 3. Boolean — true or false only
let isActive = true;
let isDeleted = false;

// 4. Undefined — declared but not assigned
let x;
console.log(x); // undefined

// 5. Null — intentionally empty
let user = null; // "there is no user"

// 6. BigInt — very large integers
let bigNum = 9007199254740991n;

// 7. Symbol — unique identifier (advanced)
let id = Symbol("id");
```

### Object Type

```javascript
// 8. Object — collections of key-value pairs
let person = { name: "Alice", age: 25 };
let numbers = [1, 2, 3];    // Arrays are objects
function greet() {}          // Functions are objects
```

### Checking Types with `typeof`

```javascript
typeof "hello"    // "string"
typeof 42         // "number"
typeof true       // "boolean"
typeof undefined  // "undefined"
typeof null       // "object"  ← famous bug in JavaScript, null is NOT an object
typeof {}         // "object"
typeof []         // "object"  ← arrays are objects
typeof function(){} // "function"
```

### Type Coercion — JavaScript's Wild Side

JavaScript automatically converts types in some situations:

```javascript
"5" + 3     // "53"  — number 3 becomes a string (concatenation wins)
"5" - 3     // 2     — string "5" becomes a number (math wins)
"5" * "2"   // 10    — both strings become numbers
true + 1    // 2     — true becomes 1
false + 1   // 1     — false becomes 0
null + 1    // 1     — null becomes 0
```

This is why using `===` (strict equality) instead of `==` (loose equality) matters — `==` allows type coercion:

```javascript
5 == "5"    // true  — coerces the string to a number (dangerous!)
5 === "5"   // false — different types, no coercion (safe)

null == undefined   // true  (loose)
null === undefined  // false (strict)
```

> **💡 Rule:** Always use `===` and `!==`. Avoid `==` and `!=`.

---

## 4. Operators

### Arithmetic Operators

```javascript
let a = 10, b = 3;

a + b   // 13  — addition
a - b   // 7   — subtraction
a * b   // 30  — multiplication
a / b   // 3.3333... — division
a % b   // 1   — modulus (remainder)
a ** b  // 1000 — exponentiation (10³)
```

### Assignment Operators

```javascript
let x = 10;

x += 5;  // x = x + 5 → 15
x -= 3;  // x = x - 3 → 12
x *= 2;  // x = x * 2 → 24
x /= 4;  // x = x / 4 → 6
x %= 4;  // x = x % 4 → 2
x **= 3; // x = x ** 3 → 8
```

### Increment and Decrement

```javascript
let n = 5;

n++;  // Post-increment: use n (5), then increase to 6
++n;  // Pre-increment: increase to 7, then use 7
n--;  // Post-decrement: use n (7), then decrease to 6
--n;  // Pre-decrement: decrease to 5, then use 5
```

### Comparison Operators

```javascript
5 === 5   // true  — strict equal (always use this)
5 !== 3   // true  — strict not equal
5 > 3     // true  — greater than
5 < 3     // false — less than
5 >= 5    // true  — greater than or equal
5 <= 4    // false — less than or equal
```

### Logical Operators

```javascript
true && false  // false — AND: both must be true
true || false  // true  — OR: at least one must be true
!true          // false — NOT: inverts the boolean

// Short-circuit evaluation
let name = null;
let display = name || "Guest"; // "Guest" — if name is falsy, use "Guest"

let user = { name: "Alice" };
let greeting = user && user.name; // "Alice" — only access .name if user exists
```

### Nullish Coalescing `??`

Like `||` but only falls back for `null` or `undefined` (not for `0`, `""`, or `false`):

```javascript
let count = 0;
let display1 = count || 10;  // 10 — oops! 0 is falsy, so falls back
let display2 = count ?? 10;  // 0  — correct! 0 is not null/undefined
```

### Optional Chaining `?.`

Safely access nested properties without crashing if something is null:

```javascript
let user = null;

// ❌ Crashes if user is null
console.log(user.address.city); // TypeError

// ✅ Returns undefined safely
console.log(user?.address?.city); // undefined

// Also works with methods and array indices
user?.greet?.();
arr?.[0];
```

### Ternary Operator

A one-line `if/else`:

```javascript
condition ? valueIfTrue : valueIfFalse

let age = 20;
let status = age >= 18 ? "adult" : "minor"; // "adult"
```

---

## 5. Conditionals

### `if` / `else if` / `else`

```javascript
let temperature = 28;

if (temperature > 35) {
  console.log("Very hot");
} else if (temperature > 25) {
  console.log("Warm");          // This runs
} else if (temperature > 15) {
  console.log("Mild");
} else {
  console.log("Cold");
}
```

### `switch`

Cleaner than a long chain of `if/else if` when comparing one value against many:

```javascript
let day = "Monday";

switch (day) {
  case "Saturday":
  case "Sunday":
    console.log("Weekend!");
    break;
  case "Monday":
    console.log("Start of the week");
    break;
  case "Friday":
    console.log("TGIF!");
    break;
  default:
    console.log("Midweek");
}
```

**The `break` statement is critical** — without it, execution "falls through" to the next case:

```javascript
let x = 1;
switch (x) {
  case 1:
    console.log("one");
    // no break — falls through!
  case 2:
    console.log("two"); // This ALSO runs when x === 1
    break;
  case 3:
    console.log("three");
}
// Logs: "one" then "two"
```

### Truthy and Falsy

Every value in JavaScript is either truthy (treated as `true` in a condition) or falsy:

```javascript
// The 6 falsy values — everything else is truthy
false
0
""          // empty string
null
undefined
NaN

// Examples
if (0)          { } // doesn't run — 0 is falsy
if ("")         { } // doesn't run — empty string is falsy
if ("hello")    { } // runs — non-empty string is truthy
if ([])         { } // runs — empty array is truthy (!)
if ({})         { } // runs — empty object is truthy (!)
if (1)          { } // runs — non-zero number is truthy
```

---

## 6. Loops

Loops repeat a block of code.

### `for` Loop

The most common. Use when you know how many times to loop:

```javascript
for (initialization; condition; update) {
  // body
}

for (let i = 0; i < 5; i++) {
  console.log(i); // 0, 1, 2, 3, 4
}

// Looping backward
for (let i = 5; i > 0; i--) {
  console.log(i); // 5, 4, 3, 2, 1
}
```

### `while` Loop

Use when you don't know in advance how many iterations you need:

```javascript
let i = 0;
while (i < 5) {
  console.log(i);
  i++; // Don't forget this or you'll loop forever!
}
```

### `do...while` Loop

Like `while`, but always runs the body **at least once** before checking the condition:

```javascript
let i = 10;
do {
  console.log(i); // Logs 10 — even though condition is false from the start
  i++;
} while (i < 5);
```

### `for...of` — Iterating Values

The cleanest way to loop over arrays (and any iterable):

```javascript
let fruits = ["apple", "banana", "cherry"];

for (let fruit of fruits) {
  console.log(fruit); // "apple", "banana", "cherry"
}

// Also works on strings
for (let char of "hello") {
  console.log(char); // "h", "e", "l", "l", "o"
}
```

### `for...in` — Iterating Object Keys

Loops over the **keys** of an object:

```javascript
let person = { name: "Alice", age: 25, city: "Paris" };

for (let key in person) {
  console.log(key, person[key]);
  // "name" "Alice"
  // "age" 25
  // "city" "Paris"
}
```

> **⚠️ Warning:** Don't use `for...in` on arrays — use `for...of` or `.forEach()`. `for...in` can iterate inherited properties and doesn't guarantee order.

### `break` and `continue`

```javascript
// break — exit the loop entirely
for (let i = 0; i < 10; i++) {
  if (i === 5) break;
  console.log(i); // 0, 1, 2, 3, 4
}

// continue — skip the current iteration, continue the loop
for (let i = 0; i < 10; i++) {
  if (i % 2 === 0) continue; // skip even numbers
  console.log(i); // 1, 3, 5, 7, 9
}
```

---

## 7. Strings

Strings are sequences of characters used to represent text.

### Creating Strings

```javascript
let single   = 'Single quotes';
let double   = "Double quotes";
let template = `Template literal — supports ${expressions}`;
```

**Template literals** (backticks) are the most powerful:

```javascript
let name  = "Alice";
let age   = 25;

// Old way (concatenation — messy)
let msg1 = "Hello, " + name + "! You are " + age + " years old.";

// Modern way (template literal — clean)
let msg2 = `Hello, ${name}! You are ${age} years old.`;

// Multi-line strings
let multiline = `
  Line 1
  Line 2
  Line 3
`;

// Expressions inside ${}
let result = `2 + 2 = ${2 + 2}`; // "2 + 2 = 4"
```

### Essential String Properties and Methods

```javascript
let str = "Hello, World!";

// Length
str.length;                    // 13

// Case
str.toUpperCase();             // "HELLO, WORLD!"
str.toLowerCase();             // "hello, world!"

// Searching
str.includes("World");         // true
str.startsWith("Hello");       // true
str.endsWith("!");             // true
str.indexOf("o");              // 4  (first occurrence)
str.lastIndexOf("o");          // 8  (last occurrence)

// Extracting
str.slice(7, 12);              // "World" (start, end — end not included)
str.slice(-6);                 // "orld!" (negative = from end)
str.substring(7, 12);         // "World" (similar to slice, no negatives)
str[0];                        // "H" (character at index 0)
str.at(-1);                    // "!" (last character — modern, cleaner)
str.charAt(0);                 // "H"

// Modifying (strings are immutable — these return NEW strings)
str.replace("World", "JS");    // "Hello, JS!"
str.replaceAll("l", "L");      // "HeLLo, WorLd!"
str.trim();                    // removes whitespace from both ends
str.trimStart();               // removes whitespace from start
str.trimEnd();                 // removes whitespace from end
str.padStart(15, "*");         // "**Hello, World!"
str.padEnd(15, ".");           // "Hello, World!.."
str.repeat(2);                 // "Hello, World!Hello, World!"

// Splitting
str.split(", ");               // ["Hello", "World!"]
"a-b-c".split("-");            // ["a", "b", "c"]
"abc".split("");               // ["a", "b", "c"]

// Joining back
["a", "b", "c"].join("-");     // "a-b-c"
```

### String Immutability

Strings cannot be changed in place — all methods return a **new** string:

```javascript
let str = "hello";
str.toUpperCase(); // Returns "HELLO" — but str is still "hello"!

// You must reassign:
str = str.toUpperCase(); // Now str is "HELLO"
```

### String Conversion

```javascript
String(42)       // "42"
String(true)     // "true"
String(null)     // "null"
(42).toString()  // "42"
(255).toString(16) // "ff" — converts to hex

// Parsing strings to numbers
Number("42")     // 42
parseInt("42px") // 42 — reads until a non-numeric character
parseFloat("3.14abc") // 3.14
+"42"            // 42 — unary + operator
```

---

## 8. Numbers

JavaScript has a single number type for both integers and decimals.

### Number Basics

```javascript
let integer = 42;
let float   = 3.14;
let negative = -100;
let scientific = 1.5e6;   // 1,500,000
let hex     = 0xFF;       // 255 in hexadecimal
let binary  = 0b1010;     // 10 in binary
let octal   = 0o17;       // 15 in octal
```

### Special Number Values

```javascript
Infinity        // 1/0 — positive infinity
-Infinity       // -1/0 — negative infinity
NaN             // "Not a Number" — result of invalid math

isNaN("hello")  // true — checks if a value is NaN
isFinite(42)    // true — checks if a value is a finite number

// NaN is the only value that is not equal to itself!
NaN === NaN     // false — use isNaN() instead
Number.isNaN(NaN) // true — stricter version (preferred)
```

### Number Methods

```javascript
let n = 3.14159;

n.toFixed(2)        // "3.14" — rounds to 2 decimal places (returns string)
n.toPrecision(4)    // "3.142" — total significant digits (returns string)
n.toString()        // "3.14159"
n.toString(2)       // Binary representation

// Number static methods
Number.isInteger(42)      // true
Number.isInteger(42.5)    // false
Number.isFinite(Infinity) // false
Number.isNaN(NaN)         // true

Number.MAX_SAFE_INTEGER   // 9007199254740991
Number.MIN_SAFE_INTEGER   // -9007199254740991
Number.EPSILON            // smallest difference between two representable numbers
```

### Floating Point Precision

A famous JavaScript pitfall:

```javascript
0.1 + 0.2 === 0.3  // false — floating point imprecision!
0.1 + 0.2          // 0.30000000000000004

// Fix: round to a known precision
(0.1 + 0.2).toFixed(1) === "0.3"  // true

// Or compare with epsilon
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON // true
```

---

## 9. Dates

The `Date` object handles dates and times.

### Creating Dates

```javascript
let now       = new Date();                     // Current date and time
let specific  = new Date("2025-12-25");         // From string
let fromParts = new Date(2025, 11, 25);         // Year, Month(0-indexed!), Day
let withTime  = new Date(2025, 11, 25, 10, 30); // Year, Month, Day, Hour, Min
let fromMs    = new Date(0);                    // Unix epoch (Jan 1 1970)

// ⚠️ Months are 0-indexed: 0=January, 11=December
new Date(2025, 0, 1)  // January 1, 2025
new Date(2025, 11, 25) // December 25, 2025
```

### Getting Date Parts

```javascript
let d = new Date("2025-07-04T15:30:00");

d.getFullYear()     // 2025
d.getMonth()        // 6 (July — remember, 0-indexed!)
d.getDate()         // 4  (day of the month)
d.getDay()          // 5  (day of week: 0=Sunday, 6=Saturday)
d.getHours()        // 15
d.getMinutes()      // 30
d.getSeconds()      // 0
d.getMilliseconds() // 0
d.getTime()         // milliseconds since Unix epoch
```

### Setting Date Parts

```javascript
let d = new Date();
d.setFullYear(2030);
d.setMonth(0);       // January
d.setDate(15);
d.setHours(12);
```

### Formatting Dates

```javascript
let d = new Date("2025-07-04");

d.toString()           // "Fri Jul 04 2025 00:00:00 GMT+0000"
d.toDateString()       // "Fri Jul 04 2025"
d.toTimeString()       // "00:00:00 GMT+0000"
d.toISOString()        // "2025-07-04T00:00:00.000Z"  ← best for storage
d.toLocaleDateString() // "7/4/2025" (format varies by locale)
d.toLocaleTimeString() // "12:00:00 AM"
d.toLocaleString()     // "7/4/2025, 12:00:00 AM"

// Internationalized formatting (modern, recommended)
new Intl.DateTimeFormat("en-US", {
  weekday: "long",
  year: "numeric",
  month: "long",
  day: "numeric"
}).format(d);
// "Friday, July 4, 2025"
```

### Date Arithmetic

Dates are stored as milliseconds — do math in milliseconds then convert:

```javascript
let now  = new Date();
let then = new Date("2025-01-01");

let diffMs   = now - then;                  // difference in milliseconds
let diffDays = diffMs / (1000 * 60 * 60 * 24); // convert to days

// Add 7 days
let nextWeek = new Date(now.getTime() + 7 * 24 * 60 * 60 * 1000);

// Today's timestamp (for performance measurement)
let start = Date.now();
// ... do stuff ...
let elapsed = Date.now() - start; // milliseconds elapsed
```

---

## 10. Arrays

Arrays are ordered lists that can hold any mix of values.

### Creating Arrays

```javascript
let fruits  = ["apple", "banana", "cherry"];
let numbers = [1, 2, 3, 4, 5];
let mixed   = [1, "hello", true, null, { name: "Alice" }];
let empty   = [];
let fromConstructor = new Array(3); // [empty × 3] — rarely needed
```

### Accessing and Modifying

```javascript
let arr = ["a", "b", "c", "d"];

arr[0]      // "a" — first element
arr[3]      // "d" — last element
arr.at(-1)  // "d" — last element (modern, cleaner)
arr.at(-2)  // "c" — second to last

arr[1] = "B"; // Mutate an element
arr.length    // 4
```

### Adding and Removing

```javascript
let arr = [1, 2, 3];

// End
arr.push(4);         // [1, 2, 3, 4] — add to end; returns new length
arr.pop();           // [1, 2, 3]    — remove from end; returns removed element

// Start
arr.unshift(0);      // [0, 1, 2, 3] — add to start; returns new length
arr.shift();         // [1, 2, 3]    — remove from start; returns removed element

// Anywhere
arr.splice(1, 1);        // Remove 1 element at index 1
arr.splice(1, 0, 99);    // Insert 99 at index 1, remove 0 elements
arr.splice(1, 1, 88, 99); // Replace element at index 1 with 88 and 99
```

### Searching

```javascript
let arr = [10, 20, 30, 20, 10];

arr.indexOf(20)       // 1 — first occurrence index, -1 if not found
arr.lastIndexOf(20)   // 3 — last occurrence index
arr.includes(30)      // true

// With custom logic
arr.find(x => x > 15)        // 20 — first element that matches
arr.findIndex(x => x > 15)   // 1  — index of first match
arr.findLast(x => x > 15)    // 20 — last element that matches
arr.some(x => x > 25)        // true  — does ANY element match?
arr.every(x => x > 5)        // true  — do ALL elements match?
```

### Transforming — The Big Three

These are the most important array methods in modern JavaScript:

```javascript
let numbers = [1, 2, 3, 4, 5];

// map — transform each element, returns a NEW array of same length
let doubled = numbers.map(n => n * 2);     // [2, 4, 6, 8, 10]
let strings = numbers.map(n => `${n}!`);   // ["1!", "2!", "3!", "4!", "5!"]

// filter — keep elements that pass a test, returns a NEW smaller array
let evens = numbers.filter(n => n % 2 === 0); // [2, 4]
let big   = numbers.filter(n => n > 3);        // [4, 5]

// reduce — boil array down to a single value
let sum     = numbers.reduce((acc, n) => acc + n, 0);  // 15
let product = numbers.reduce((acc, n) => acc * n, 1);  // 120
let max     = numbers.reduce((acc, n) => n > acc ? n : acc, -Infinity); // 5
```

### Other Useful Array Methods

```javascript
let a = [1, 2, 3];
let b = [4, 5, 6];

// Combining
let combined = [...a, ...b];           // [1, 2, 3, 4, 5, 6] (spread)
let also     = a.concat(b);           // [1, 2, 3, 4, 5, 6]

// Flattening
[[1, 2], [3, 4]].flat();              // [1, 2, 3, 4]
[1, [2, [3, [4]]]].flat(Infinity);    // [1, 2, 3, 4] — fully flatten
numbers.flatMap(n => [n, n * 2]);     // [1, 2, 2, 4, 3, 6, ...]

// Sorting (mutates original!)
[3, 1, 2].sort();                     // [1, 2, 3] — lexicographic (strings)
[10, 9, 100].sort((a, b) => a - b);  // [9, 10, 100] — numeric ascending
[10, 9, 100].sort((a, b) => b - a);  // [100, 10, 9] — numeric descending

// Slicing (non-mutating)
[1, 2, 3, 4, 5].slice(1, 4);         // [2, 3, 4] (start, end not included)
[1, 2, 3, 4, 5].slice(-2);           // [4, 5]

// Reversing (mutates original!)
[1, 2, 3].reverse();                  // [3, 2, 1]

// Iteration
[1, 2, 3].forEach(n => console.log(n)); // Runs for each; returns nothing

// Copying (important — arrays are passed by reference)
let copy1 = [...arr];        // spread copy
let copy2 = arr.slice();     // slice copy
let copy3 = Array.from(arr); // Array.from copy
```

### Destructuring

Unpack array values into variables:

```javascript
let [first, second, third] = [1, 2, 3];
// first=1, second=2, third=3

// Skip elements
let [a, , c] = [1, 2, 3]; // a=1, c=3

// Rest operator
let [head, ...tail] = [1, 2, 3, 4]; // head=1, tail=[2,3,4]

// Default values
let [x = 10, y = 20] = [5]; // x=5, y=20
```

---

## 11. Sets

A `Set` is a collection of **unique values** — duplicates are automatically removed.

### Creating and Using Sets

```javascript
let set = new Set([1, 2, 3, 2, 1]); // Set {1, 2, 3} — duplicates removed

set.add(4);       // Set {1, 2, 3, 4}
set.add(2);       // Set {1, 2, 3, 4} — 2 already exists, nothing happens
set.delete(3);    // Set {1, 2, 4}
set.has(2);       // true
set.has(99);      // false
set.size;         // 3
set.clear();      // Set {} — empties the set
```

### Iterating Sets

```javascript
let set = new Set(["a", "b", "c"]);

for (let value of set) {
  console.log(value); // "a", "b", "c"
}

set.forEach(value => console.log(value));

// Convert to array
let arr = [...set];        // ["a", "b", "c"]
let arr2 = Array.from(set); // same
```

### The #1 Use Case — Removing Duplicates

```javascript
let arr = [1, 2, 3, 2, 1, 4, 3];
let unique = [...new Set(arr)]; // [1, 2, 3, 4]
```

One of the most common one-liners in JavaScript.

### Set Operations (Math-style)

```javascript
let a = new Set([1, 2, 3, 4]);
let b = new Set([3, 4, 5, 6]);

// Union (all elements from both)
let union = new Set([...a, ...b]); // {1, 2, 3, 4, 5, 6}

// Intersection (only elements in both)
let intersection = new Set([...a].filter(x => b.has(x))); // {3, 4}

// Difference (in a but not in b)
let difference = new Set([...a].filter(x => !b.has(x))); // {1, 2}
```

---

## 12. Objects

Objects are collections of **key-value pairs** (properties). They're the most important data structure in JavaScript.

### Creating Objects

```javascript
// Object literal (most common)
let person = {
  name: "Alice",
  age: 25,
  city: "Paris",
  isActive: true
};

// Empty object
let empty = {};

// Computed property names
let key = "color";
let obj = { [key]: "blue" }; // { color: "blue" }
```

### Accessing Properties

```javascript
let person = { name: "Alice", age: 25 };

// Dot notation (preferred when key is known)
person.name   // "Alice"
person.age    // 25

// Bracket notation (use when key is dynamic or has special characters)
person["name"]         // "Alice"
let prop = "age";
person[prop]           // 25 — dynamic key

// Optional chaining for nested objects
person?.address?.city  // undefined (no crash)
```

### Modifying Objects

```javascript
let person = { name: "Alice" };

person.age = 25;         // Add property
person.name = "Bob";     // Update property
delete person.name;      // Remove property

// Check if property exists
"age" in person          // true
person.hasOwnProperty("age") // true
```

### Shorthand and Methods

```javascript
let name = "Alice";
let age  = 25;

// Shorthand property names (ES6)
let person = { name, age }; // Same as { name: name, age: age }

// Methods inside objects
let user = {
  name: "Alice",
  greet() {                  // Method shorthand
    return `Hi, I'm ${this.name}`;
  },
  greetOld: function() {     // Old way — avoid in object literals
    return `Hi, I'm ${this.name}`;
  }
};

user.greet(); // "Hi, I'm Alice"
```

### Object Destructuring

```javascript
let person = { name: "Alice", age: 25, city: "Paris" };

// Basic destructuring
let { name, age } = person;
// name = "Alice", age = 25

// Rename while destructuring
let { name: personName } = person;
// personName = "Alice"

// Default values
let { country = "France" } = person;
// country = "France" (default, since person.country is undefined)

// Rest in destructuring
let { name: n, ...rest } = person;
// n = "Alice", rest = { age: 25, city: "Paris" }

// Nested destructuring
let { address: { city } } = { address: { city: "Paris" } };
// city = "Paris"
```

### Spread and Merge

```javascript
let a = { x: 1, y: 2 };
let b = { y: 3, z: 4 };

// Merge objects (later keys win)
let merged = { ...a, ...b };   // { x: 1, y: 3, z: 4 }

// Clone an object (shallow copy)
let clone = { ...a };

// Add/override properties when cloning
let updated = { ...a, y: 99 }; // { x: 1, y: 99 }
```

### Useful Object Methods

```javascript
let person = { name: "Alice", age: 25, city: "Paris" };

Object.keys(person)     // ["name", "age", "city"]
Object.values(person)   // ["Alice", 25, "Paris"]
Object.entries(person)  // [["name","Alice"], ["age",25], ["city","Paris"]]

// Convert entries back to object
Object.fromEntries([["name","Alice"],["age",25]]) // { name:"Alice", age:25 }

// Freeze — makes object immutable
const config = Object.freeze({ host: "localhost", port: 3000 });
config.port = 8080; // Silently fails (or throws in strict mode)

// Merge into first object (mutates target)
Object.assign(target, source1, source2);
```

### Iterating Objects

```javascript
let person = { name: "Alice", age: 25 };

// for...in
for (let key in person) {
  console.log(`${key}: ${person[key]}`);
}

// Object.entries with destructuring
for (let [key, value] of Object.entries(person)) {
  console.log(`${key}: ${value}`);
}

// Convert to array then use array methods
Object.entries(person)
  .filter(([k, v]) => typeof v === "string")
  .forEach(([k, v]) => console.log(k, v));
```

---

## 13. Maps

A `Map` is like an object — it stores key-value pairs — but with important differences:

| | Object | Map |
|---|---|---|
| Key types | Strings/Symbols only | **Any type** (objects, functions, etc.) |
| Order | Not guaranteed | **Insertion order guaranteed** |
| Size | Manual (`Object.keys().length`) | `.size` property |
| Iteration | `for...in`, `Object.keys()` | Direct iteration |
| Performance | Good for most | **Better for frequent add/delete** |

### Creating and Using Maps

```javascript
let map = new Map();

// set(key, value)
map.set("name", "Alice");
map.set(42, "the answer");
map.set(true, "boolean key");

// An object as a key — impossible with plain objects!
let objKey = { id: 1 };
map.set(objKey, "user data");

// get(key)
map.get("name");    // "Alice"
map.get(42);        // "the answer"
map.get(objKey);    // "user data"

// Other methods
map.has("name");    // true
map.delete("name"); // removes
map.size;           // number of entries
map.clear();        // empties the map
```

### Initializing with Values

```javascript
let map = new Map([
  ["name", "Alice"],
  ["age", 25],
  ["city", "Paris"]
]);
```

### Iterating Maps

```javascript
let map = new Map([["a", 1], ["b", 2], ["c", 3]]);

// Keys, values, entries
for (let key of map.keys())            { console.log(key); }
for (let value of map.values())        { console.log(value); }
for (let [key, value] of map.entries()) { console.log(key, value); }
for (let [key, value] of map)          { console.log(key, value); } // same as entries

map.forEach((value, key) => console.log(key, value));
```

### Converting Between Map and Object

```javascript
// Object → Map
let obj = { a: 1, b: 2 };
let map = new Map(Object.entries(obj));

// Map → Object
let back = Object.fromEntries(map);
```

---

## 14. Functions

Functions are reusable blocks of code. They're the building block of all JavaScript programs.

### Function Declaration

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

greet("Alice"); // "Hello, Alice!"
```

Function declarations are **hoisted** — you can call them before they're defined in the file.

### Function Expression

```javascript
const greet = function(name) {
  return `Hello, ${name}!`;
};
```

Not hoisted — must be defined before use.

### Arrow Functions (ES6)

The modern, concise syntax:

```javascript
// Full syntax
const greet = (name) => {
  return `Hello, ${name}!`;
};

// One parameter: parentheses optional
const greet = name => {
  return `Hello, ${name}!`;
};

// Single expression: implicit return, no braces needed
const greet = name => `Hello, ${name}!`;

// No parameters: empty parentheses required
const sayHi = () => "Hello!";

// Returning an object: wrap in parentheses
const getUser = () => ({ name: "Alice", age: 25 });
```

### Parameters and Arguments

```javascript
// Default parameters
function greet(name = "World") {
  return `Hello, ${name}!`;
}
greet()         // "Hello, World!"
greet("Alice")  // "Hello, Alice!"

// Rest parameters — collects extra arguments into an array
function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3, 4, 5); // 15

// Destructuring parameters
function display({ name, age }) {
  console.log(`${name} is ${age}`);
}
display({ name: "Alice", age: 25 }); // "Alice is 25"
```

### Return Values

```javascript
function add(a, b) {
  return a + b; // Returns the value — execution stops here
  console.log("never reached");
}

// Without return, functions return undefined
function doSomething() {
  console.log("done");
}
let result = doSomething(); // result is undefined
```

### First-Class Functions

In JavaScript, functions are values — you can store them, pass them, and return them:

```javascript
// Store in a variable
const fn = () => "hello";

// Pass as an argument (callback)
[1, 2, 3].map(n => n * 2);

// Store in an object (method)
const obj = {
  greet: () => "hello"
};

// Return from a function (factory / closure)
function multiplier(factor) {
  return (number) => number * factor;
}
const double = multiplier(2);
const triple = multiplier(3);
double(5); // 10
triple(5); // 15
```

### Closures

A function that "remembers" variables from its outer scope even after that scope has closed:

```javascript
function makeCounter() {
  let count = 0; // This variable is "closed over"

  return {
    increment() { count++; },
    decrement() { count--; },
    value()     { return count; }
  };
}

const counter = makeCounter();
counter.increment();
counter.increment();
counter.increment();
counter.decrement();
counter.value(); // 2
```

`count` is private — only accessible through the returned methods.

### `this` in Functions

`this` refers to the calling context:

```javascript
const user = {
  name: "Alice",
  greetRegular: function() {
    return `Hi, I'm ${this.name}`; // this = user
  },
  greetArrow: () => {
    return `Hi, I'm ${this.name}`; // this = outer scope (NOT user!)
  }
};

user.greetRegular(); // "Hi, I'm Alice"
user.greetArrow();   // "Hi, I'm undefined" — arrow functions don't bind 'this'
```

> **💡 Rule:** Use regular functions (`function` keyword or shorthand) for object methods. Use arrow functions everywhere else.

---

## 15. Scope

Scope determines where variables are accessible.

### Global Scope

Variables declared outside any function or block are global — accessible everywhere:

```javascript
let globalVar = "I'm global";

function test() {
  console.log(globalVar); // "I'm global" — accessible inside function
}
```

### Function Scope

Variables declared inside a function exist only within that function:

```javascript
function myFunc() {
  let local = "I'm local";
  console.log(local); // "I'm local"
}
myFunc();
console.log(local); // ReferenceError — local doesn't exist here
```

### Block Scope

`let` and `const` are block-scoped — they exist only within their `{}` block:

```javascript
{
  let blockVar = "inside";
  const blockConst = "also inside";
  console.log(blockVar); // "inside"
}
console.log(blockVar); // ReferenceError
```

`var` is NOT block-scoped (only function-scoped) — this is one of its main problems.

### Lexical Scope (Scope Chain)

Inner functions can access variables from outer functions — this is the basis of closures:

```javascript
let outer = "outer";

function outerFn() {
  let middle = "middle";

  function innerFn() {
    let inner = "inner";
    console.log(inner);   // "inner"    — own scope
    console.log(middle);  // "middle"   — parent scope
    console.log(outer);   // "outer"    — grandparent scope
  }

  innerFn();
}
```

### Hoisting

Variable and function declarations are "hoisted" to the top of their scope:

```javascript
// Function declarations are fully hoisted
greet(); // "Hello!" — works even before the declaration
function greet() { console.log("Hello!"); }

// var declarations are hoisted but NOT their value
console.log(x); // undefined (not an error — hoisted, but value isn't)
var x = 5;

// let/const are hoisted but in a "temporal dead zone" — accessing before declaration throws
console.log(y); // ReferenceError
let y = 5;
```

> **💡 Tip:** Don't rely on hoisting. Declare variables and functions before using them — your code will be much easier to understand.

---

## 16. Math

The `Math` object provides mathematical constants and functions.

### Math Constants

```javascript
Math.PI       // 3.141592653589793
Math.E        // 2.718281828459045 — Euler's number
Math.SQRT2    // 1.4142135623730951
Math.LN2      // 0.6931471805599453
Math.LN10     // 2.302585092994046
```

### Rounding

```javascript
Math.round(4.5)   // 5  — rounds to nearest integer
Math.round(4.4)   // 4
Math.ceil(4.1)    // 5  — always rounds UP
Math.floor(4.9)   // 4  — always rounds DOWN
Math.trunc(4.9)   // 4  — removes decimal part (no rounding)
Math.trunc(-4.9)  // -4 — (trunc vs floor: -4 vs -5)
```

### Absolute Value, Sign, Power, Root

```javascript
Math.abs(-5)        // 5
Math.sign(-5)       // -1  (returns -1, 0, or 1)
Math.sign(0)        //  0
Math.sign(5)        //  1
Math.pow(2, 10)     // 1024
Math.sqrt(16)       // 4
Math.cbrt(27)       // 3
Math.hypot(3, 4)    // 5  — Pythagorean hypotenuse
```

### Min, Max, Clamp

```javascript
Math.min(3, 1, 4, 1, 5) // 1
Math.max(3, 1, 4, 1, 5) // 5

// With arrays — use spread
Math.min(...[3, 1, 4]) // 1
Math.max(...[3, 1, 4]) // 4

// Clamping a value between min and max
function clamp(value, min, max) {
  return Math.min(Math.max(value, min), max);
}
clamp(15, 0, 10) // 10
clamp(-5, 0, 10) // 0
clamp(7,  0, 10) // 7
```

### Random Numbers

```javascript
Math.random()  // Random float: 0 (inclusive) to 1 (exclusive)

// Random float between min and max
function randomFloat(min, max) {
  return Math.random() * (max - min) + min;
}

// Random integer between min and max (inclusive)
function randomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

randomInt(1, 6)  // Simulates a dice roll: 1, 2, 3, 4, 5, or 6
randomInt(0, 100) // Random percentage
```

### Logarithms and Trigonometry

```javascript
Math.log(Math.E)  // 1    — natural log
Math.log2(8)      // 3    — log base 2
Math.log10(1000)  // 3    — log base 10

// Trig (arguments in radians)
Math.sin(Math.PI / 2) // 1
Math.cos(0)           // 1
Math.tan(Math.PI / 4) // 1

// Convert degrees to radians
const toRad = deg => deg * (Math.PI / 180);
Math.sin(toRad(90)) // 1
```

---

## 17. Error Handling

Errors are inevitable. Good error handling makes your program resilient instead of broken.

### Types of Errors

```javascript
// SyntaxError — code can't be parsed (caught at compile time)
let x = ; // SyntaxError: Unexpected token

// ReferenceError — using an undeclared variable
console.log(y); // ReferenceError: y is not defined

// TypeError — wrong type for an operation
null.toString() // TypeError: Cannot read properties of null

// RangeError — value out of valid range
new Array(-1)   // RangeError: Invalid array length

// URIError — malformed URI
decodeURIComponent("%")  // URIError

// EvalError — rare, related to eval()
```

### `try` / `catch` / `finally`

The core error handling construct:

```javascript
try {
  // Code that might throw an error
  let result = riskyOperation();
  console.log(result);
} catch (error) {
  // Runs only if an error is thrown
  console.error("Something went wrong:", error.message);
} finally {
  // Always runs — error or not
  console.log("Cleanup complete");
}
```

### The Error Object

The `error` in `catch (error)` has useful properties:

```javascript
try {
  null.toString();
} catch (error) {
  console.log(error.name);    // "TypeError"
  console.log(error.message); // "Cannot read properties of null"
  console.log(error.stack);   // Full stack trace (for debugging)
}
```

### Throwing Errors

You can throw your own errors:

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero");
  }
  return a / b;
}

try {
  divide(10, 0);
} catch (e) {
  console.log(e.message); // "Division by zero"
}
```

### Custom Error Types

Extend `Error` to create domain-specific errors:

```javascript
class ValidationError extends Error {
  constructor(field, message) {
    super(message);
    this.name  = "ValidationError";
    this.field = field;
  }
}

class NotFoundError extends Error {
  constructor(resource) {
    super(`${resource} not found`);
    this.name = "NotFoundError";
    this.statusCode = 404;
  }
}

try {
  throw new ValidationError("email", "Invalid email format");
} catch (e) {
  if (e instanceof ValidationError) {
    console.log(`Validation failed on field: ${e.field}`);
    console.log(e.message); // "Invalid email format"
  } else if (e instanceof NotFoundError) {
    console.log(`404: ${e.message}`);
  } else {
    throw e; // Re-throw unknown errors
  }
}
```

### Error Handling with Async Code

```javascript
// With Promises
fetch("https://api.example.com/data")
  .then(response => response.json())
  .catch(error => console.error("Fetch failed:", error));

// With async/await (cleaner)
async function loadData() {
  try {
    const response = await fetch("https://api.example.com/data");
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Failed to load:", error.message);
    return null; // Return a safe fallback
  }
}
```

### Best Practices

```javascript
// ✅ Catch specific errors
catch (e) {
  if (e instanceof TypeError) { /* handle type issues */ }
  else throw e; // Re-throw anything unexpected
}

// ✅ Never swallow errors silently
catch (e) {
  // Don't do this — empty catch hides bugs:
}

// ✅ Use finally for cleanup
try {
  db.open();
  db.query("SELECT ...");
} finally {
  db.close(); // Always close, even if query fails
}

// ✅ Validate before operating (fail fast)
function processUser(user) {
  if (!user) throw new Error("User is required");
  if (!user.name) throw new ValidationError("name", "Name is required");
  // proceed safely...
}
```

---

## 18. Quick Reference Cheat Sheet

### Variables

```javascript
const x = 1;    // Immutable binding (preferred)
let   y = 2;    // Mutable
// Never use var
```

### Types

```javascript
typeof value    // Check type
Number("42")    // Convert to number
String(42)      // Convert to string
Boolean(0)      // false
```

### Operators Cheat Sheet

```javascript
===  !==        // Strict equality (always use these)
&&   ||   !     // Logical AND, OR, NOT
??              // Nullish coalescing (fallback for null/undefined only)
?.              // Optional chaining (safe property access)
? :             // Ternary (one-line if/else)
...             // Spread / Rest
```

### Loops

```javascript
for (let i = 0; i < n; i++) { }           // Known count
for (let item of array)     { }           // Array values
for (let key in object)     { }           // Object keys
while (condition)           { }           // Unknown count
```

### String Quick Reference

```javascript
str.length          str.slice(s, e)       str.split(",")
str.toUpperCase()   str.includes("x")    str.trim()
str.replace(a, b)   str.startsWith("x")  str.padStart(n)
`${expression}`     str.at(-1)           str.indexOf("x")
```

### Array Quick Reference

```javascript
// Mutating             // Non-mutating
arr.push(x)            arr.map(fn)
arr.pop()              arr.filter(fn)
arr.unshift(x)         arr.reduce(fn, init)
arr.shift()            arr.slice(s, e)
arr.splice(i, n)       arr.find(fn)
arr.sort(fn)           arr.some(fn) / arr.every(fn)
arr.reverse()          arr.includes(x)
                       [...arr] // copy
```

### Object Quick Reference

```javascript
Object.keys(obj)       // ["key1", "key2"]
Object.values(obj)     // [val1, val2]
Object.entries(obj)    // [["key1", val1], ...]
{ ...obj, key: val }  // Clone + update
const { a, b } = obj  // Destructure
```

### Math Quick Reference

```javascript
Math.round/ceil/floor/trunc(n)
Math.min/max(...arr)
Math.abs/sign(n)
Math.pow(base, exp) / Math.sqrt(n)
Math.random()   // 0 to <1
Math.floor(Math.random() * max) // 0 to max-1
```

### Error Handling

```javascript
try {
  riskyCode();
} catch (e) {
  console.error(e.message);
} finally {
  cleanup();
}

throw new Error("message");
throw new TypeError("message");
e instanceof ErrorType  // Check error type
```

### The Patterns You'll Use 80% of the Time

```javascript
// Safe access
obj?.prop?.nested ?? "default"

// Deduplicate
[...new Set(arr)]

// Remove duplicates and transform
arr.filter(Boolean)       // Remove falsy values
arr.filter((v,i,a) => a.indexOf(v) === i) // Unique (no Set)

// Object from keys
Object.fromEntries(Object.entries(obj).map(([k,v]) => [k, transform(v)]))

// Random integer
Math.floor(Math.random() * (max - min + 1)) + min

// Clamp
Math.min(Math.max(value, min), max)

// Sum an array
arr.reduce((a, b) => a + b, 0)

// Group by
arr.reduce((groups, item) => {
  const key = item.category;
  (groups[key] ??= []).push(item);
  return groups;
}, {})
```

---

## What to Practice Next

1. **Build a to-do list** — practice arrays, objects, functions, and DOM manipulation
2. **Build a temperature converter** — practice numbers, math, and conditionals
3. **Build a word frequency counter** — practice strings, loops, Maps, and reduce
4. **Build a simple quiz** — practice arrays of objects, conditionals, and score tracking
5. **Build a date countdown timer** — practice the Date object and arithmetic
6. **Write a validator function** — practice error throwing, custom error classes, and try/catch
7. **Implement `map`, `filter`, `reduce` from scratch** — the deepest way to understand functions and loops

The best way to learn JavaScript is to build things, hit errors, and understand why. Every bug is a lesson. 🚀
