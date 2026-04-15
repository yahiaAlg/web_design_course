# 📕 JavaScript Fundamentals — Exercise Workbook
### Companion to Mini-Book 4 · Web Development Crash Course Series

---

> **How to use this workbook:**
> Each exercise has three parts:
> - 🎯 **The Challenge** — what you need to build
> - 💡 **Hints & Steps** — a guided path to think through it
> - ✅ **Full Solution** — the complete answer with detailed explanations of the *why* and *how*
>
> **Golden rule:** Always try the exercise yourself first — even if you get stuck. Struggling is where the real learning happens. Only look at the solution after giving it a genuine attempt.

---

## 📖 Table of Contents

- [Unit 1 — Variables & Data Types](#unit-1)
- [Unit 2 — Operators & Expressions](#unit-2)
- [Unit 3 — Conditions & Decision Making](#unit-3)
- [Unit 4 — Loops & Iteration](#unit-4)
- [Unit 5 — Functions](#unit-5)
- [Unit 6 — Arrays](#unit-6)
- [Unit 7 — Objects](#unit-7)
- [Unit 8 — The DOM — Selecting & Reading](#unit-8)
- [Unit 9 — DOM Manipulation](#unit-9)
- [Unit 10 — Events](#unit-10)
- [Unit 11 — Form Validation](#unit-11)
- [Unit 12 — Async JavaScript & Fetch](#unit-12)
- [Unit 13 — Mixed Challenges (Putting It All Together)](#unit-13)

---

<a name="unit-1"></a>
## Unit 1 — Variables & Data Types

---

### Exercise 1.1 — Your First Variables

**🎯 Challenge:**
Declare variables to store the following information about a person, then print a sentence to the console using all of them:
- Full name
- Age
- City
- Whether they are a student (yes/no)

Expected output:
```
Alice Smith is 28 years old, lives in London, and is a student: true
```

---

**💡 Hints & Steps:**

1. Think about which values will never change and which might — choose `const` or `let` accordingly.
2. A sentence that combines multiple variables is much cleaner with a **template literal** (backtick strings) than with `+` concatenation.
3. Template literals look like: `` `Hello ${variableName}!` ``
4. "Whether they are a student" is a yes/no question — which data type is that?

---

**✅ Solution:**

```javascript
const fullName = "Alice Smith";
const age = 28;
const city = "London";
const isStudent = true;

console.log(`${fullName} is ${age} years old, lives in ${city}, and is a student: ${isStudent}`);
```

**Why this works — step by step:**

- `const` is used for all four variables because none of these values need to change in this script. Use `const` by default — it's a safety net that prevents accidental reassignment.
- `fullName`, `age`, `city` are `String`, `Number`, and `String` types respectively.
- `isStudent` is a **Boolean** — the correct type for any true/false fact. Don't use `"yes"` or `"no"` strings when a boolean is cleaner.
- The template literal `` `...${variable}...` `` automatically converts each variable to a string and inserts it. It reads almost like plain English, which makes your code self-explanatory.

---

### Exercise 1.2 — Understanding `typeof`

**🎯 Challenge:**
Without running any code, predict what `typeof` will return for each of these values. Then run the code and check your predictions:

```javascript
typeof "hello world"
typeof 42
typeof 3.14
typeof true
typeof false
typeof undefined
typeof null
typeof []
typeof {}
```

---

**💡 Hints & Steps:**

1. There are 7 primitive types in JavaScript: string, number, bigint, boolean, undefined, symbol, null.
2. Arrays and objects — what do they have in common in terms of type?
3. `null` has a famous quirk — look it up or predict it and verify.

---

**✅ Solution:**

```javascript
console.log(typeof "hello world"); // "string"
console.log(typeof 42);            // "number"
console.log(typeof 3.14);          // "number"  ← integers and decimals are BOTH "number"
console.log(typeof true);          // "boolean"
console.log(typeof false);         // "boolean"
console.log(typeof undefined);     // "undefined"
console.log(typeof null);          // "object"  ← famous JavaScript quirk!
console.log(typeof []);            // "object"  ← arrays are objects
console.log(typeof {});            // "object"
```

**Why this matters:**

- JavaScript only has **one** number type — `42` and `3.14` are both `"number"`. There's no separate `int` or `float` like in some other languages.
- `typeof null` returning `"object"` is a **known bug** in JavaScript that was never fixed (fixing it would have broken the internet). When you need to check for null specifically, always use `=== null`.
- Arrays are technically objects in JavaScript — to check if something is truly an array, use `Array.isArray(value)` instead of `typeof`.

```javascript
// Better way to check for arrays:
Array.isArray([]);    // true
Array.isArray({});    // false
Array.isArray("hi");  // false
```

---

### Exercise 1.3 — Type Conversion Surprises

**🎯 Challenge:**
Predict the output of each line, then verify. Explain *why* each result is what it is.

```javascript
console.log("5" + 3);
console.log("5" - 3);
console.log("5" * "2");
console.log(true + true);
console.log(false + 1);
console.log("10" > 9);
console.log(Number(""));
console.log(Number("hello"));
console.log(Boolean(""));
console.log(Boolean("0"));
```

---

**💡 Hints & Steps:**

1. The `+` operator has two jobs: addition and string concatenation. Which one wins when types conflict?
2. `-`, `*`, `/` only do math — what does JavaScript do when it encounters a string with these?
3. `true` and `false` have numeric values — what are they?
4. What's the difference between an empty string `""` and the string `"0"`?

---

**✅ Solution:**

```javascript
console.log("5" + 3);      // "53"    — + sees a string, becomes concatenation
console.log("5" - 3);      // 2       — - forces both to numbers
console.log("5" * "2");    // 10      — * forces both to numbers
console.log(true + true);  // 2       — true = 1, so 1 + 1
console.log(false + 1);    // 1       — false = 0, so 0 + 1
console.log("10" > 9);     // true    — string "10" converted to number 10
console.log(Number(""));   // 0       — empty string becomes 0
console.log(Number("hello")); // NaN  — can't convert "hello" to a number
console.log(Boolean(""));  // false   — empty string is falsy
console.log(Boolean("0")); // true    — "0" is a non-empty string, so truthy!
```

**The key mental models:**

- `+` is greedy for strings: if *either* operand is a string, it concatenates. All other math operators (`-`, `*`, `/`, `%`) are greedy for numbers and convert strings first.
- `true` is `1` and `false` is `0` numerically. This is why `true + true === 2`.
- **Falsy values** — only 6 things are false in JS: `false`, `0`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy — including `"0"`, `"false"`, `[]`, and `{}`.
- `NaN` means "Not a Number" — it's what you get when math fails. Weirdly, `typeof NaN === "number"`. Check for NaN with `isNaN(value)`.

---

### Exercise 1.4 — const vs let in Practice

**🎯 Challenge:**
The following code has mistakes. Find them, explain why each is wrong, and fix them.

```javascript
const userName = "Alice";
userName = "Bob";

let MAX_SCORE = 100;

const currentScore;
currentScore = 50;

var oldStyleVar = "avoid me";
```

---

**✅ Solution & Explanation:**

```javascript
// ❌ Problem 1: Reassigning a const
const userName = "Alice";
userName = "Bob"; // TypeError: Assignment to constant variable

// ✅ Fix: Use let if the value needs to change
let userName = "Alice";
userName = "Bob"; // Now fine

// ─────────────────────────────────────────

// ❌ Problem 2: MAX_SCORE looks like a constant (SCREAMING_SNAKE_CASE)
// but is declared with let, which allows reassignment
let MAX_SCORE = 100;

// ✅ Fix: Use const for values that never change
const MAX_SCORE = 100;

// ─────────────────────────────────────────

// ❌ Problem 3: const must be initialised at declaration
const currentScore; // SyntaxError: Missing initializer in const declaration
currentScore = 50;

// ✅ Fix: Either initialise immediately with const...
const currentScore = 50;
// ...or use let if you need to assign later
let currentScore;
currentScore = 50; // This works with let

// ─────────────────────────────────────────

// ❌ Problem 4: var is outdated
var oldStyleVar = "avoid me";

// ✅ Fix: Use let or const instead
const oldStyleVar = "avoid me";
```

**The mental model for choosing:**
> Ask yourself: "Will this value ever change?"
> - **No** → `const` (most variables fall here)
> - **Yes** → `let`
> - **Never** → `var` (nothing should use var in modern JS)

---

<a name="unit-2"></a>
## Unit 2 — Operators & Expressions

---

### Exercise 2.1 — The Difference Between `==` and `===`

**🎯 Challenge:**
Predict each result and explain why:

```javascript
console.log(0 == false);
console.log(0 === false);
console.log("" == false);
console.log("" === false);
console.log(null == undefined);
console.log(null === undefined);
console.log(1 == "1");
console.log(1 === "1");
```

---

**✅ Solution:**

```javascript
console.log(0 == false);         // true  — both coerce to 0
console.log(0 === false);        // false — different types (number vs boolean)
console.log("" == false);        // true  — both coerce to 0/falsy
console.log("" === false);       // false — different types (string vs boolean)
console.log(null == undefined);  // true  — special JS rule: they're "loosely equal"
console.log(null === undefined);  // false — different types
console.log(1 == "1");           // true  — "1" coerced to number 1
console.log(1 === "1");          // false — number vs string
```

**Why you should ALWAYS use `===`:**

`==` performs **type coercion** — it converts values to the same type before comparing. The rules are complex and unintuitive (as you can see above). `===` checks both value AND type, with no surprises.

**The rule:** Use `===` and `!==` for every comparison. The only exception some developers make is `value == null` to check for both `null` and `undefined` at once — but even then, being explicit is safer.

---

### Exercise 2.2 — Logical Operators as Decision Makers

**🎯 Challenge:**
Without using `if` statements, write expressions that:

1. Set `displayName` to `username` if it exists, otherwise `"Guest"`
2. Set `discount` to `memberDiscount` if it exists, otherwise `0`
3. Log `"Access granted"` only if `isLoggedIn` is `true` AND `hasPermission` is `true`
4. Log `"Show banner"` if `isNewUser` is `true` OR `hasPromo` is `true`

---

**💡 Hints:**
- `||` returns the first **truthy** value it finds
- `&&` returns the first **falsy** value, or the last value if all are truthy
- `??` (nullish coalescing) returns the right side only if the left is `null` or `undefined`

---

**✅ Solution:**

```javascript
// Setup values to test with
const username = "";         // Empty string — falsy!
const memberDiscount = 0;    // Zero — falsy!
const isLoggedIn = true;
const hasPermission = true;
const isNewUser = false;
const hasPromo = true;

// 1. username || "Guest"
//    "" is falsy, so || moves to the next value: "Guest"
const displayName = username || "Guest";
console.log(displayName); // "Guest"

// BUT: what if username is "0" or "false" (weird but valid usernames)?
// Use ?? (nullish coalescing) — only falls back if the value is null/undefined
const username2 = null;
const displayName2 = username2 ?? "Guest";
console.log(displayName2); // "Guest"

const username3 = "";
const displayName3 = username3 ?? "Guest";
console.log(displayName3); // "" — empty string is kept! (it's not null/undefined)

// 2. memberDiscount ?? 0
//    memberDiscount is 0 — with ||, 0 is falsy so you'd get the fallback
//    With ??, 0 is kept because 0 is not null/undefined
const discount = memberDiscount ?? 0;
console.log(discount); // 0 (the actual stored value, not the fallback)

// 3. && short-circuit: only runs the right side if left is truthy
isLoggedIn && hasPermission && console.log("Access granted"); // "Access granted"

// 4. || short-circuit: runs the right side if left is falsy
// Actually || doesn't "run" things — let's rethink this
// For logging based on a condition, && is the right tool:
(isNewUser || hasPromo) && console.log("Show banner"); // "Show banner" (hasPromo is true)
```

**The intuition:**
- `||` = "use this, or if it's empty/false, use that" → great for default values
- `&&` = "only do this if that other thing is true" → great for conditional execution
- `??` = "use this, unless it's literally nothing (null/undefined)" → safer default values when `0` or `""` are valid

---

### Exercise 2.3 — Building a Price Calculator

**🎯 Challenge:**
Write a script (no functions yet — just variables and operators) that calculates:

- Base price: `120`
- Discount: `15%`
- Tax rate: `20%`
- Final price = (base price − discount amount) + tax

Print a breakdown:
```
Base price: $120.00
Discount (15%): -$18.00
After discount: $102.00
Tax (20%): $20.40
Final price: $122.40
```

---

**💡 Hints:**
- Calculate each value step by step, storing each in a variable.
- To format numbers to 2 decimal places, use `.toFixed(2)` — it returns a string.

---

**✅ Solution:**

```javascript
const basePrice = 120;
const discountRate = 0.15;   // 15% as a decimal
const taxRate = 0.20;        // 20% as a decimal

// Step 1: Calculate the discount amount
const discountAmount = basePrice * discountRate;
// 120 * 0.15 = 18

// Step 2: Price after removing the discount
const priceAfterDiscount = basePrice - discountAmount;
// 120 - 18 = 102

// Step 3: Calculate tax on the discounted price
const taxAmount = priceAfterDiscount * taxRate;
// 102 * 0.20 = 20.40

// Step 4: Final price
const finalPrice = priceAfterDiscount + taxAmount;
// 102 + 20.40 = 122.40

// Print the breakdown
console.log(`Base price: $${basePrice.toFixed(2)}`);
console.log(`Discount (${discountRate * 100}%): -$${discountAmount.toFixed(2)}`);
console.log(`After discount: $${priceAfterDiscount.toFixed(2)}`);
console.log(`Tax (${taxRate * 100}%): $${taxAmount.toFixed(2)}`);
console.log(`Final price: $${finalPrice.toFixed(2)}`);
```

**Why break it into steps?**
Each variable documents what the step represents. If you wrote `120 * 0.85 * 1.20` in one line, it would give the same answer, but nobody (including you in 2 weeks) would understand what `0.85` or `1.20` mean. **Code is for humans to read, not just computers to execute.**

---

<a name="unit-3"></a>
## Unit 3 — Conditions & Decision Making

---

### Exercise 3.1 — The Traffic Light

**🎯 Challenge:**
Write a function... wait, no functions yet! Write a block of code using `let` and `if/else if/else` that:

- Has a variable `light` set to `"green"`, `"yellow"`, or `"red"`
- Logs the appropriate instruction: `"Go"`, `"Slow down"`, or `"Stop"`
- If `light` is any other value, logs `"Unknown signal"`

---

**✅ Solution:**

```javascript
let light = "green"; // Try changing this to "yellow", "red", or "purple"

if (light === "green") {
  console.log("Go");
} else if (light === "yellow") {
  console.log("Slow down");
} else if (light === "red") {
  console.log("Stop");
} else {
  console.log("Unknown signal");
}
```

**When to use `if/else if` vs `switch`:**
This example compares a single variable against specific values — a perfect candidate for a `switch`. Let's rewrite it:

```javascript
switch (light) {
  case "green":
    console.log("Go");
    break;
  case "yellow":
    console.log("Slow down");
    break;
  case "red":
    console.log("Stop");
    break;
  default:
    console.log("Unknown signal");
}
```

The `switch` version is cleaner here. Use `switch` when you're matching **one variable** against **many exact values**. Use `if/else if` when your conditions are complex expressions (like `age > 18 && hasTicket`).

---

### Exercise 3.2 — Grade Calculator

**🎯 Challenge:**
Given a numeric score (0–100), log the letter grade:

| Score | Grade |
|---|---|
| 90–100 | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| 0–59 | F |

Also handle invalid scores (below 0 or above 100).

---

**💡 Hints:**
- Check the invalid range first. Why? Because if you check `score >= 90` first, a score of `150` would pass.
- Once you've confirmed the score is valid, you only need to check the lower bound of each range. Why?

---

**✅ Solution:**

```javascript
let score = 83;

if (score < 0 || score > 100) {
  console.log("Invalid score");
} else if (score >= 90) {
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
// Output: "Grade: B"
```

**Why only check the lower bound?**
This is the key insight: by the time the code reaches `score >= 80`, we already know `score < 90` (because that condition failed). So we don't need to write `score >= 80 && score < 90`. The `else if` chain makes the upper bound implicit. This is a great example of **using control flow to simplify logic**.

---

### Exercise 3.3 — Even/Odd/Zero Detector

**🎯 Challenge:**
Write code that, given a number, logs:
- `"Zero"` if the number is exactly 0
- `"Positive even"`, `"Positive odd"`, `"Negative even"`, or `"Negative odd"` otherwise

---

**💡 Hints:**
- To check even/odd: the **modulo operator** `%` gives the remainder after division. `10 % 2 === 0` means 10 is even (no remainder). `7 % 2 === 1` means 7 is odd.
- You'll need to combine two conditions using `&&`.

---

**✅ Solution:**

```javascript
let num = -7;

if (num === 0) {
  console.log("Zero");
} else if (num > 0 && num % 2 === 0) {
  console.log("Positive even");
} else if (num > 0 && num % 2 !== 0) {
  console.log("Positive odd");
} else if (num < 0 && num % 2 === 0) {
  console.log("Negative even");
} else {
  console.log("Negative odd");
}
// Output: "Negative odd"
```

**A cleaner approach using nested conditions:**

```javascript
if (num === 0) {
  console.log("Zero");
} else {
  // We know num is not 0, so check positive/negative first
  const sign = num > 0 ? "Positive" : "Negative";
  const parity = num % 2 === 0 ? "even" : "odd";
  console.log(`${sign} ${parity}`);
}
```

This version uses two ternary operators to compute the `sign` and `parity` separately, then combines them. Notice how splitting the problem into smaller questions (`is it positive? is it even?`) makes the logic easier to follow.

---

### Exercise 3.4 — Truthy/Falsy Guard

**🎯 Challenge:**
A user profile has these fields. Write conditions (using truthiness, not `=== ""`) to print warnings for missing fields:

```javascript
const profile = {
  name: "Alice",
  bio: "",
  age: 0,
  website: null,
  twitter: undefined
};
```

Print `"Missing: bio"`, `"Missing: age"`, `"Missing: website"`, `"Missing: twitter"` — but NOT `"Missing: name"` because it has a value.

**Wait — there's a problem.** `age` is `0`, which is falsy, but `0` could be a valid age. How do you handle that?

---

**✅ Solution:**

```javascript
const profile = {
  name: "Alice",
  bio: "",
  age: 0,
  website: null,
  twitter: undefined
};

// Simple truthiness check — this has a problem with age: 0
if (!profile.name)    console.log("Missing: name");    // Won't print ✅
if (!profile.bio)     console.log("Missing: bio");     // Prints ✅
if (!profile.age)     console.log("Missing: age");     // Prints ⚠️ — but 0 is valid!
if (!profile.website) console.log("Missing: website"); // Prints ✅
if (!profile.twitter) console.log("Missing: twitter"); // Prints ✅

// ─────────────────────────────────────
// Better solution for age (use === null || === undefined, i.e., == null)
// This won't flag 0 as missing:
if (profile.age === null || profile.age === undefined) {
  console.log("Missing: age");
}
// Or more concisely:
if (profile.age == null) {  // == null catches BOTH null and undefined
  console.log("Missing: age");
}
// Since profile.age is 0 (not null or undefined), this won't print ✅
```

**The takeaway:**
Truthy/falsy is a convenient shortcut, but it fails when **valid values happen to be falsy** (like `0`, `false`, or `""`). For those cases, explicitly check `=== null` or `=== undefined` (or `== null` to catch both). Knowing when to use each is a key part of the JavaScript programmer's mindset.

---

<a name="unit-4"></a>
## Unit 4 — Loops & Iteration

---

### Exercise 4.1 — FizzBuzz (The Classic)

**🎯 Challenge:**
Print numbers 1 to 30. But:
- If the number is divisible by 3, print `"Fizz"` instead
- If divisible by 5, print `"Buzz"` instead
- If divisible by both 3 and 5, print `"FizzBuzz"` instead

---

**💡 Hints:**
- Use the modulo `%` operator: `n % 3 === 0` means n is divisible by 3.
- Order matters! Check the "both" case first. Why?

---

**✅ Solution:**

```javascript
for (let i = 1; i <= 30; i++) {
  if (i % 3 === 0 && i % 5 === 0) {
    console.log("FizzBuzz");
  } else if (i % 3 === 0) {
    console.log("Fizz");
  } else if (i % 5 === 0) {
    console.log("Buzz");
  } else {
    console.log(i);
  }
}
```

**Why check `FizzBuzz` first?**
If you checked `% 3` first, 15 would print "Fizz" and never reach the "FizzBuzz" check. The `else if` chain means only ONE branch runs. The most specific condition must come first.

**Alternative — building the string:**
```javascript
for (let i = 1; i <= 30; i++) {
  let output = "";
  if (i % 3 === 0) output += "Fizz";
  if (i % 5 === 0) output += "Buzz";
  console.log(output || i);  // If output is still "", print i instead
}
```
This version builds the output string piece by piece. Because the checks are independent `if`s (not `else if`), both can run. If neither ran, `output` is `""` (falsy), so `output || i` prints the number. Elegant!

---

### Exercise 4.2 — Multiplication Table

**🎯 Challenge:**
Ask the user which multiplication table they want (e.g., 7), then print:
```
1 × 7 = 7
2 × 7 = 14
...
10 × 7 = 70
```

For this exercise, just set the number as a variable (don't worry about `prompt()` yet).

---

**✅ Solution:**

```javascript
const tableOf = 7; // Change this to any number

for (let i = 1; i <= 10; i++) {
  const result = i * tableOf;
  console.log(`${i} × ${tableOf} = ${result}`);
}
```

**Breaking down the loop:**
- `let i = 1` — start counting at 1 (not 0, because multiplication tables start at 1)
- `i <= 10` — go up to and including 10
- `i++` — add 1 each time
- Inside the loop, `i` is our current row number, and `result` is the calculated answer

---

### Exercise 4.3 — Sum of Numbers

**🎯 Challenge:**
Calculate the sum of all integers from 1 to 100 using a loop. The answer should be 5050.

---

**💡 Hints:**
- You need a variable outside the loop to accumulate the total.
- Each iteration, add the current number to the running total.
- This pattern — building up a result across iterations — is called an **accumulator**.

---

**✅ Solution:**

```javascript
let total = 0; // The accumulator — starts at 0

for (let i = 1; i <= 100; i++) {
  total = total + i; // Or: total += i
}

console.log(`Sum of 1 to 100 is: ${total}`); // 5050
```

**The accumulator pattern** is one of the most fundamental programming patterns. You will use it constantly:
1. Initialise a variable to a "neutral" value (`0` for addition, `1` for multiplication, `""` for string building, `[]` for collecting items)
2. Loop through each item
3. Update the accumulator inside the loop
4. Use the final accumulated value after the loop

---

### Exercise 4.4 — Find Items in a List

**🎯 Challenge:**
Given this array:
```javascript
const words = ["apple", "banana", "cherry", "apricot", "avocado", "blueberry", "almond"];
```

Using a loop (no array methods like `.filter()` yet), find and print all words that start with the letter `"a"`.

---

**💡 Hints:**
- `word[0]` gives you the first character of a string.
- Or use `word.startsWith("a")` — it returns `true` or `false`.

---

**✅ Solution:**

```javascript
const words = ["apple", "banana", "cherry", "apricot", "avocado", "blueberry", "almond"];

for (const word of words) {
  if (word[0] === "a") {
    console.log(word);
  }
}
// Output: apple, apricot, avocado, almond
```

**Why `for...of` instead of a classic `for` loop?**
When you need to access each item but don't need the index, `for...of` is cleaner:

```javascript
// Classic for loop — you have to manage 'i' yourself
for (let i = 0; i < words.length; i++) {
  if (words[i][0] === "a") {
    console.log(words[i]);
  }
}

// for...of — directly gives you each item
for (const word of words) {
  if (word[0] === "a") {
    console.log(word);
  }
}
```

Both work. Use classic `for` when you need the index. Use `for...of` when you just need each item.

---

### Exercise 4.5 — `break` and `continue` in Action

**🎯 Challenge:**
Part A: Loop through numbers 1–20. Stop the loop entirely when you hit a number divisible by 7.

Part B: Loop through numbers 1–20 and print all numbers EXCEPT those divisible by 3.

---

**✅ Solution:**

```javascript
// Part A — break
console.log("Part A:");
for (let i = 1; i <= 20; i++) {
  if (i % 7 === 0) {
    console.log(`Stopped at ${i}`);
    break; // Exit the loop immediately
  }
  console.log(i);
}
// Prints 1, 2, 3, 4, 5, 6, then "Stopped at 7"

// Part B — continue
console.log("Part B:");
for (let i = 1; i <= 20; i++) {
  if (i % 3 === 0) {
    continue; // Skip the rest of this iteration, go to next
  }
  console.log(i);
}
// Prints everything except 3, 6, 9, 12, 15, 18
```

**Mental model:**
- `break` = "I'm done with this loop entirely, exit now"
- `continue` = "I'm done with THIS iteration, skip to the next one"

Think of `continue` as: "If this condition is true, pretend this iteration never happened."

---

<a name="unit-5"></a>
## Unit 5 — Functions

---

### Exercise 5.1 — Your First Function

**🎯 Challenge:**
Write a function called `greet` that:
- Takes a `name` parameter
- Takes an optional `timeOfDay` parameter (default: `"day"`)
- Returns a greeting string like `"Good day, Alice!"` or `"Good morning, Bob!"`

---

**✅ Solution:**

```javascript
function greet(name, timeOfDay = "day") {
  return `Good ${timeOfDay}, ${name}!`;
}

console.log(greet("Alice"));             // "Good day, Alice!"
console.log(greet("Bob", "morning"));    // "Good morning, Bob!"
console.log(greet("Charlie", "evening")); // "Good evening, Charlie!"
```

**Key concepts:**
- `timeOfDay = "day"` is a **default parameter** — it's used only when the caller doesn't pass that argument.
- `return` sends a value back to whoever called the function. Without `return`, the function returns `undefined`.
- The function doesn't `console.log` — it `return`s. This makes it **reusable**: the caller decides what to do with the result (log it, store it, use it in another expression).

---

### Exercise 5.2 — Arrow Function Transformation

**🎯 Challenge:**
Rewrite these three functions as arrow functions:

```javascript
function double(n) {
  return n * 2;
}

function isEven(n) {
  return n % 2 === 0;
}

function formatName(firstName, lastName) {
  return `${firstName} ${lastName}`;
}
```

---

**✅ Solution:**

```javascript
// When the function body is a single expression that you want to return,
// you can omit the curly braces AND the return keyword.

// Long form arrow function
const double = (n) => {
  return n * 2;
};

// Short form (implicit return) — cleaner for simple one-liners
const double = n => n * 2;
// Single parameter → parentheses are optional

const isEven = n => n % 2 === 0;
// Returns true or false from the expression

const formatName = (firstName, lastName) => `${firstName} ${lastName}`;
// Multiple parameters → parentheses required

// All three work identically to the originals:
console.log(double(5));              // 10
console.log(isEven(4));              // true
console.log(formatName("Alice", "Smith")); // "Alice Smith"
```

**When to use arrow functions vs regular functions:**
- **Arrow functions** — great for short callbacks and when you want concise syntax
- **Regular functions** — better for methods inside objects (because of how `this` works, covered in later learning)
- For top-level utility functions, either is fine — pick one style and be consistent

---

### Exercise 5.3 — Function That Returns a Function (Closure Preview)

**🎯 Challenge:**
Write a function `makeMultiplier(factor)` that returns a new function. The returned function should take a number and multiply it by `factor`.

```javascript
const triple = makeMultiplier(3);
console.log(triple(5));   // 15
console.log(triple(10));  // 30

const double = makeMultiplier(2);
console.log(double(7));   // 14
```

---

**💡 Hints:**
- Your outer function `makeMultiplier` should `return` another function.
- The inner function uses `factor` from the outer function's scope — this is called a **closure**.

---

**✅ Solution:**

```javascript
function makeMultiplier(factor) {
  // We return a NEW function here
  return function(number) {
    return number * factor;
    // 'factor' is from the outer function's scope — this is a closure!
  };
}

const triple = makeMultiplier(3);
const double = makeMultiplier(2);
const tenX   = makeMultiplier(10);

console.log(triple(5));   // 15
console.log(double(7));   // 14
console.log(tenX(4));     // 40

// Arrow function version:
const makeMultiplier = factor => number => number * factor;
// Read this as: "a function that takes factor, returns a function that takes number, returns number * factor"
```

**What is a closure?**
A closure is when an inner function "remembers" the variables from the outer function, even after the outer function has finished. When you call `makeMultiplier(3)`, it creates a new scope where `factor = 3`. The returned function keeps a reference to that scope. So `triple` will always multiply by `3`, and `double` will always multiply by `2`.

This is powerful because you can create **specialised functions from a general one**.

---

### Exercise 5.4 — Higher-Order Functions: map, filter, reduce

**🎯 Challenge:**
Given this data:
```javascript
const products = [
  { name: "Laptop",  price: 999,  inStock: true  },
  { name: "Phone",   price: 699,  inStock: false },
  { name: "Tablet",  price: 499,  inStock: true  },
  { name: "Monitor", price: 349,  inStock: true  },
  { name: "Keyboard",price: 89,   inStock: false }
];
```

Using `.filter()`, `.map()`, and `.reduce()`, in one chain:
1. Filter to only in-stock products
2. Extract just their prices
3. Calculate the total of those prices

---

**💡 Hints:**
- `.filter(product => ...)` keeps items where the function returns `true`
- `.map(product => ...)` transforms each item into something else
- `.reduce((total, price) => ..., 0)` combines all items into one value

---

**✅ Solution:**

```javascript
// Step by step first — to understand what each part does:

// Step 1: Filter — keep only in-stock products
const inStockProducts = products.filter(product => product.inStock);
console.log(inStockProducts);
// [{name:"Laptop",...}, {name:"Tablet",...}, {name:"Monitor",...}]

// Step 2: Map — extract just the prices
const prices = inStockProducts.map(product => product.price);
console.log(prices);
// [999, 499, 349]

// Step 3: Reduce — sum all prices
const total = prices.reduce((sum, price) => sum + price, 0);
console.log(total);
// 1847

// Now as a single chain:
const grandTotal = products
  .filter(product => product.inStock)
  .map(product => product.price)
  .reduce((sum, price) => sum + price, 0);

console.log(`Total of in-stock products: $${grandTotal}`);
// "Total of in-stock products: $1847"
```

**Understanding `.reduce()` step by step:**
```
reduce((sum, price) => sum + price, 0)
                                    ↑
                         Initial value of 'sum'

Iteration 1: sum = 0,    price = 999  → returns 999
Iteration 2: sum = 999,  price = 499  → returns 1498
Iteration 3: sum = 1498, price = 349  → returns 1847
Final result: 1847
```

The "accumulator" pattern from Exercise 4.3 is exactly what `.reduce()` does — but as a functional method instead of a loop.

---

<a name="unit-6"></a>
## Unit 6 — Arrays

---

### Exercise 6.1 — Array Builder

**🎯 Challenge:**
Start with an empty array. Using only `push`, `unshift`, and direct assignment:
1. Add `"banana"` to the end
2. Add `"apple"` to the beginning
3. Add `"cherry"` to the end
4. Replace the middle element with `"mango"`

Log the array after each step.

---

**✅ Solution:**

```javascript
const fruits = [];

// Step 1
fruits.push("banana");
console.log(fruits); // ["banana"]

// Step 2
fruits.unshift("apple");
console.log(fruits); // ["apple", "banana"]

// Step 3
fruits.push("cherry");
console.log(fruits); // ["apple", "banana", "cherry"]

// Step 4: The middle element is at index 1 (0-indexed: 0=apple, 1=banana, 2=cherry)
fruits[1] = "mango";
console.log(fruits); // ["apple", "mango", "cherry"]
```

**Array indexing — the core concept:**
Arrays are zero-indexed, meaning the first element is at index `0`. So for an array of 3 items, the valid indices are `0`, `1`, `2`. The last index is always `array.length - 1`.

---

### Exercise 6.2 — Destructuring in Real Life

**🎯 Challenge:**
Given:
```javascript
const topScores = [95, 88, 76, 65, 52];
const userProfile = { name: "Alice", age: 30, city: "London", plan: "premium" };
```

1. Destructure `topScores` to get the top 3 scores into variables `gold`, `silver`, `bronze`
2. Destructure `userProfile` to get `name` and `city`, renaming `city` to `location`
3. Destructure `userProfile` getting `name`, `plan`, and a `country` with a default of `"Unknown"`

---

**✅ Solution:**

```javascript
// 1. Array destructuring — position-based
const [gold, silver, bronze] = topScores;
console.log(gold, silver, bronze); // 95 88 76

// 2. Object destructuring — name-based, with renaming
const { name, city: location } = userProfile;
console.log(name, location); // "Alice" "London"
// Note: 'city' no longer exists as a variable name — it was renamed to 'location'

// 3. With a default value for a missing key
const { name: userName, plan, country = "Unknown" } = userProfile;
console.log(userName, plan, country); // "Alice" "premium" "Unknown"
// 'country' isn't in userProfile, so it uses the default "Unknown"
```

**Why is destructuring so useful?**
In real code, you'll constantly receive objects from APIs or functions and need to pull out specific fields. Destructuring lets you do this in one line and gives the extracted values clean, local variable names. Compare:

```javascript
// Without destructuring:
const name = userProfile.name;
const city = userProfile.city;
const plan = userProfile.plan;

// With destructuring:
const { name, city, plan } = userProfile;
```

---

### Exercise 6.3 — Transforming a Dataset

**🎯 Challenge:**
```javascript
const students = [
  { name: "Alice", score: 88 },
  { name: "Bob",   score: 56 },
  { name: "Carol", score: 74 },
  { name: "Dave",  score: 92 },
  { name: "Eve",   score: 45 },
];
```

1. Create an array of just the names of students who passed (score ≥ 60)
2. Create an array of objects with `{ name, grade }` where grade is "Pass" or "Fail"
3. Find the student with the highest score (without using `.sort()`)

---

**✅ Solution:**

```javascript
// 1. Names of passing students
const passingNames = students
  .filter(student => student.score >= 60)
  .map(student => student.name);
console.log(passingNames); // ["Alice", "Carol", "Dave"]

// 2. All students with pass/fail grade
const graded = students.map(student => ({
  name: student.name,
  grade: student.score >= 60 ? "Pass" : "Fail"
}));
console.log(graded);
// [{ name: "Alice", grade: "Pass" }, { name: "Bob", grade: "Fail" }, ...]

// Note the ({ ... }) syntax when returning an object literal from an arrow function.
// Without the outer (), JavaScript thinks the { is a code block, not an object.

// 3. Student with highest score using reduce
const topStudent = students.reduce((best, current) => {
  return current.score > best.score ? current : best;
});
console.log(topStudent); // { name: "Dave", score: 92 }
```

**How does the `reduce` in step 3 work?**
```
Iteration 1: best = {Alice, 88},  current = {Bob, 56}   → 56 < 88  → keep Alice
Iteration 2: best = {Alice, 88},  current = {Carol, 74} → 74 < 88  → keep Alice
Iteration 3: best = {Alice, 88},  current = {Dave, 92}  → 92 > 88  → swap to Dave
Iteration 4: best = {Dave,  92},  current = {Eve, 45}   → 45 < 92  → keep Dave
Result: { name: "Dave", score: 92 }
```

---

<a name="unit-7"></a>
## Unit 7 — Objects

---

### Exercise 7.1 — Build a Library Book Object

**🎯 Challenge:**
Create an object `book` with: `title`, `author`, `year`, `pages`, `isAvailable` (boolean), and a method `getInfo()` that returns a string like:
`"'The Hobbit' by J.R.R. Tolkien (1937) — 310 pages"`

Also write a function `checkOut(book)` that sets `isAvailable` to `false` and logs a confirmation.

---

**✅ Solution:**

```javascript
const book = {
  title: "The Hobbit",
  author: "J.R.R. Tolkien",
  year: 1937,
  pages: 310,
  isAvailable: true,

  getInfo() {
    return `'${this.title}' by ${this.author} (${this.year}) — ${this.pages} pages`;
  }
};

console.log(book.getInfo());
// "'The Hobbit' by J.R.R. Tolkien (1937) — 310 pages"

// Note: 'this' inside the method refers to the object itself (book)
// So 'this.title' is the same as 'book.title' but more flexible

function checkOut(book) {
  if (!book.isAvailable) {
    console.log(`"${book.title}" is already checked out.`);
    return;
  }
  book.isAvailable = false;
  console.log(`"${book.title}" has been checked out successfully.`);
}

checkOut(book); // "The Hobbit" has been checked out successfully.
checkOut(book); // "The Hobbit" is already checked out.
console.log(book.isAvailable); // false
```

**Why does modifying `book` inside `checkOut` work?**
Objects in JavaScript are passed **by reference**. When you pass `book` to `checkOut`, you're not passing a copy — you're passing a reference to the same object. So `book.isAvailable = false` inside the function changes the real object.

---

### Exercise 7.2 — Iterating Over Object Data

**🎯 Challenge:**
Given a shopping cart object:
```javascript
const cart = {
  apple: 3,
  banana: 5,
  milk: 2,
  bread: 1
};
```

1. Print each item and quantity: `"apple: 3"`
2. Calculate the total number of items
3. Create an array of item names sorted alphabetically

---

**✅ Solution:**

```javascript
const cart = { apple: 3, banana: 5, milk: 2, bread: 1 };

// 1. Print each item
for (const [item, quantity] of Object.entries(cart)) {
  console.log(`${item}: ${quantity}`);
}
// apple: 3 / banana: 5 / milk: 2 / bread: 1

// 2. Total number of items
const totalItems = Object.values(cart).reduce((sum, qty) => sum + qty, 0);
console.log(`Total items: ${totalItems}`); // Total items: 11

// 3. Sorted item names
const sortedItems = Object.keys(cart).sort();
console.log(sortedItems); // ["apple", "banana", "bread", "milk"]
```

**`Object.keys/values/entries` — the trio:**
- `Object.keys(obj)` → `["apple", "banana", "milk", "bread"]` (just keys)
- `Object.values(obj)` → `[3, 5, 2, 1]` (just values)
- `Object.entries(obj)` → `[["apple", 3], ["banana", 5], ...]` (key-value pairs, perfect for looping)

---

<a name="unit-8"></a>
## Unit 8 — The DOM: Selecting & Reading

> **Setup:** For all DOM exercises, create an HTML file and link a `script.js`. Do your JavaScript work in the script file.

---

### Exercise 8.1 — Select and Inspect

**🎯 Challenge:**
Create this HTML and then, using JavaScript (in the console or a script), answer these questions about the page:
1. What is the text content of the `h1`?
2. How many `<li>` items are there?
3. What is the `href` of the first link?
4. What is the parent element of the `<ul>`?

```html
<body>
  <h1 id="page-title">My Favourite Things</h1>
  <nav>
    <a href="/home">Home</a>
    <a href="/about">About</a>
  </nav>
  <main>
    <ul id="favourites">
      <li>Mountains</li>
      <li>Coffee</li>
      <li>JavaScript</li>
      <li>Good books</li>
    </ul>
  </main>
</body>
```

---

**✅ Solution:**

```javascript
// 1. Text content of h1
const title = document.querySelector("#page-title");
console.log(title.textContent); // "My Favourite Things"

// 2. How many <li> items
const listItems = document.querySelectorAll("li");
console.log(listItems.length); // 4

// 3. href of the first link
const firstLink = document.querySelector("nav a");
console.log(firstLink.href);           // "http://yoursite.com/home" (full URL)
console.log(firstLink.getAttribute("href")); // "/home" (exactly as written in HTML)

// 4. Parent element of <ul>
const list = document.querySelector("#favourites");
console.log(list.parentElement);        // <main>...</main>
console.log(list.parentElement.tagName); // "MAIN"
```

**`href` vs `getAttribute("href")`:**
`element.href` gives you the full absolute URL (the browser resolves it). `getAttribute("href")` gives you the exact value written in the HTML. For links that use relative paths like `/home`, you'll often want `getAttribute` to get the clean value.

---

### Exercise 8.2 — Traversing the DOM Tree

**🎯 Challenge:**
Using the same HTML from 8.1, use JavaScript to:
1. Get the **last** `<li>` element
2. Get the **second** `<a>` in the nav
3. Starting from the `<ul>`, navigate to the `<h1>` (go up, then select)
4. Get all `<li>` elements and log whether each one's text length is more than 6 characters

---

**✅ Solution:**

```javascript
const ul = document.querySelector("#favourites");

// 1. Last <li>
const lastItem = ul.lastElementChild;
console.log(lastItem.textContent); // "Good books"

// 2. Second <a> in nav
const secondLink = document.querySelectorAll("nav a")[1]; // Index 1 = second
console.log(secondLink.textContent); // "About"

// 3. From <ul>, navigate to <h1>
// ul → parent is <main> → parent is <body> → querySelector finds h1
const h1 = ul.parentElement.parentElement.querySelector("h1");
console.log(h1.textContent); // "My Favourite Things"
// Better: just use document.querySelector("h1") — navigation is for when you
// need something relative to a specific element

// 4. Check each li text length
const items = document.querySelectorAll("li");
items.forEach(item => {
  const isLong = item.textContent.length > 6;
  console.log(`"${item.textContent}" — longer than 6? ${isLong}`);
});
// "Mountains" — longer than 6? true
// "Coffee" — longer than 6? false
// "JavaScript" — longer than 6? true
// "Good books" — longer than 6? true
```

---

<a name="unit-9"></a>
## Unit 9 — DOM Manipulation

---

### Exercise 9.1 — Text and Class Toggler

**🎯 Challenge:**
Create a page with a `<p>` that says "This is my paragraph."
Add two buttons: "Highlight" and "Reset".
- "Highlight" should add a class `highlighted` (yellow background, bold text) to the paragraph
- "Reset" should remove that class

---

**✅ Solution:**

**HTML:**
```html
<p id="my-para">This is my paragraph.</p>
<button id="highlight-btn">Highlight</button>
<button id="reset-btn">Reset</button>
```

**CSS:**
```css
.highlighted {
  background-color: yellow;
  font-weight: bold;
  padding: 4px 8px;
}
```

**JavaScript:**
```javascript
const para = document.querySelector("#my-para");
const highlightBtn = document.querySelector("#highlight-btn");
const resetBtn = document.querySelector("#reset-btn");

highlightBtn.addEventListener("click", () => {
  para.classList.add("highlighted");
});

resetBtn.addEventListener("click", () => {
  para.classList.remove("highlighted");
});
```

**Why classes instead of inline styles?**
Notice that the actual visual styling lives in CSS, not JavaScript. The JavaScript only adds and removes a class. This is the right separation of concerns:
- CSS decides **what `highlighted` looks like**
- JavaScript decides **when to apply it**

If you later want to change the highlight colour, you edit CSS — not JavaScript. This is much easier to maintain.

---

### Exercise 9.2 — Dynamic List Builder

**🎯 Challenge:**
Build a page where:
- There's a text input and an "Add" button
- Clicking "Add" creates a new `<li>` with the input text and appends it to a `<ul>`
- After adding, clear the input and focus it (ready for the next item)
- If the input is empty, don't add anything

---

**✅ Solution:**

**HTML:**
```html
<input type="text" id="item-input" placeholder="Add an item...">
<button id="add-btn">Add</button>
<ul id="item-list"></ul>
```

**JavaScript:**
```javascript
const input = document.querySelector("#item-input");
const addBtn = document.querySelector("#add-btn");
const list = document.querySelector("#item-list");

addBtn.addEventListener("click", () => {
  // Step 1: Get and trim the input value
  const text = input.value.trim();

  // Step 2: Guard clause — don't proceed if empty
  if (text === "") return; // 'return' exits the function early

  // Step 3: Create the new element
  const li = document.createElement("li");
  li.textContent = text; // textContent is safe — no XSS risk

  // Step 4: Add it to the list
  list.appendChild(li);

  // Step 5: Reset the input
  input.value = "";
  input.focus(); // Move cursor back to input for next entry
});
```

**What is `.trim()`?**
`" hello ".trim()` returns `"hello"` — it removes whitespace from both ends. This prevents users from adding items that are just spaces. Always trim user input before using it.

**What is a "guard clause"?**
`if (text === "") return;` is a guard clause — it checks a precondition early and exits if it's not met. This keeps your code flat and readable, instead of wrapping everything in an `if` block.

---

### Exercise 9.3 — Dark Mode Toggle

**🎯 Challenge:**
Build a button that toggles dark mode on the entire page. Dark mode should:
- Change the background to `#1a1a2e` and text to `#e0e0e0`
- Change the button label to "Light Mode" when in dark mode, "Dark Mode" when in light mode

---

**✅ Solution:**

**HTML:**
```html
<body>
  <button id="theme-btn">Dark Mode</button>
  <h1>Welcome to my page</h1>
  <p>This content switches between light and dark mode.</p>
</body>
```

**CSS:**
```css
body {
  background: #ffffff;
  color: #1a1a1a;
  transition: background 0.3s, color 0.3s; /* Smooth transition */
}

body.dark-mode {
  background: #1a1a2e;
  color: #e0e0e0;
}
```

**JavaScript:**
```javascript
const themeBtn = document.querySelector("#theme-btn");

themeBtn.addEventListener("click", () => {
  // classList.toggle returns true if the class was added, false if removed
  const isDark = document.body.classList.toggle("dark-mode");

  // Update button label based on current state
  themeBtn.textContent = isDark ? "Light Mode" : "Dark Mode";
});
```

**`classList.toggle()` is perfect here:**
It adds the class if it's not there, removes it if it is — and returns `true` or `false` indicating the new state. This is the exact behaviour we need for a toggle, so we don't need to check `contains()` separately.

---

<a name="unit-10"></a>
## Unit 10 — Events

---

### Exercise 10.1 — Click Counter

**🎯 Challenge:**
Build a counter with three buttons:
- `+` increments by 1
- `−` decrements by 1 (but never below 0)
- `Reset` sets it back to 0

Display the count in a `<span>`. Change the colour of the count to red if it's 0, green if it's positive.

---

**✅ Solution:**

**HTML:**
```html
<button id="dec-btn">−</button>
<span id="count-display">0</span>
<button id="inc-btn">+</button>
<button id="reset-btn">Reset</button>
```

**CSS:**
```css
#count-display {
  font-size: 2rem;
  font-weight: bold;
  margin: 0 16px;
}
.zero    { color: red; }
.positive { color: green; }
```

**JavaScript:**
```javascript
let count = 0; // Our state — the single source of truth

const display = document.querySelector("#count-display");
const incBtn = document.querySelector("#inc-btn");
const decBtn = document.querySelector("#dec-btn");
const resetBtn = document.querySelector("#reset-btn");

// This function updates the UI to match the current state
function render() {
  display.textContent = count;
  display.className = count === 0 ? "zero" : "positive";
}

incBtn.addEventListener("click", () => {
  count++;
  render();
});

decBtn.addEventListener("click", () => {
  if (count > 0) count--; // Guard: never go below 0
  render();
});

resetBtn.addEventListener("click", () => {
  count = 0;
  render();
});

render(); // Run once on load to set initial state
```

**The key pattern — State + Render:**
Notice we have:
1. **State** (`let count = 0`) — the data
2. **Render function** — reads state and updates the DOM
3. **Events** — modify state, then call render

This is the foundation of how modern web apps work (React, Vue, etc. all follow this pattern). Never modify the DOM directly based on the DOM — always update state first, then re-render.

---

### Exercise 10.2 — Keyboard Event Logger

**🎯 Challenge:**
Build a page that:
- Has a text area and a `<div>` below it
- As the user types, the div shows: how many characters have been typed, the last key pressed, and whether Shift was held

---

**✅ Solution:**

**HTML:**
```html
<textarea id="editor" placeholder="Start typing..." rows="4" cols="40"></textarea>
<div id="key-info">
  <p>Characters: <span id="char-count">0</span></p>
  <p>Last key: <span id="last-key">—</span></p>
  <p>Shift held: <span id="shift-held">No</span></p>
</div>
```

**JavaScript:**
```javascript
const editor = document.querySelector("#editor");
const charCount = document.querySelector("#char-count");
const lastKey = document.querySelector("#last-key");
const shiftHeld = document.querySelector("#shift-held");

editor.addEventListener("keydown", (event) => {
  // event.key gives us the actual key name: "a", "Enter", "Shift", etc.
  lastKey.textContent = event.key;
  shiftHeld.textContent = event.shiftKey ? "Yes" : "No";
});

editor.addEventListener("input", () => {
  // 'input' fires after the value has changed — good for counting characters
  charCount.textContent = editor.value.length;
});
```

**Why two separate event listeners?**
- `keydown` fires when a key is pressed — gives us key info (which key, modifiers)
- `input` fires when the value actually changes — best for reading `.value`

You could combine them, but keeping them separate respects their different responsibilities.

---

### Exercise 10.3 — Event Delegation (Interactive List)

**🎯 Challenge:**
Build a to-do list where:
- Items can be added via a form
- Each item has a "Done" button that marks it as complete (strikethrough + grey)
- Each item has a "Delete" button that removes it
- Use **event delegation** — only one listener on the `<ul>`

---

**✅ Solution:**

**HTML:**
```html
<form id="todo-form">
  <input type="text" id="todo-input" placeholder="Add a task..." required>
  <button type="submit">Add</button>
</form>
<ul id="todo-list"></ul>
```

**CSS:**
```css
.todo-item { display: flex; gap: 10px; padding: 8px; align-items: center; }
.todo-item.done span { text-decoration: line-through; color: #999; }
.done-btn  { background: #22c55e; color: white; border: none; padding: 4px 10px; border-radius: 4px; cursor: pointer; }
.delete-btn{ background: #ef4444; color: white; border: none; padding: 4px 10px; border-radius: 4px; cursor: pointer; }
```

**JavaScript:**
```javascript
const form = document.querySelector("#todo-form");
const input = document.querySelector("#todo-input");
const list = document.querySelector("#todo-list");

// Add task on form submit
form.addEventListener("submit", (e) => {
  e.preventDefault(); // Stop form from reloading the page

  const text = input.value.trim();
  if (!text) return; // Guard clause

  const li = document.createElement("li");
  li.className = "todo-item";
  li.innerHTML = `
    <span>${text}</span>
    <button class="done-btn">Done</button>
    <button class="delete-btn">Delete</button>
  `;
  // Note: 'text' was set by us, not the user typing raw HTML, so it's safe here.
  // For a production app, use textContent for the span to be extra safe.

  list.appendChild(li);
  input.value = "";
  input.focus();
});

// ONE listener on the parent list handles ALL buttons (event delegation)
list.addEventListener("click", (e) => {
  const clickedItem = e.target.closest(".todo-item");
  // .closest() walks UP the DOM tree to find the nearest matching ancestor
  if (!clickedItem) return; // Click was not inside a .todo-item

  if (e.target.classList.contains("done-btn")) {
    clickedItem.classList.toggle("done");
  }

  if (e.target.classList.contains("delete-btn")) {
    clickedItem.remove();
  }
});
```

**Why `.closest()` instead of `.parentElement`?**
`.closest(selector)` walks up the DOM tree and returns the first ancestor matching the selector. If you click the `<span>` text inside the `<li>`, `e.target` is the `<span>`, and `e.target.parentElement` is the `<li>`. But if the HTML structure changes (e.g., you add a wrapper `<div>` inside the `<li>`), `.parentElement` breaks. `.closest(".todo-item")` always finds the `<li>` regardless of nesting depth.

---

<a name="unit-11"></a>
## Unit 11 — Form Validation

---

### Exercise 11.1 — Simple Login Validation

**🎯 Challenge:**
Build a login form that validates:
- Username: required, min 3 characters
- Password: required, min 6 characters
- Show inline error messages under each field
- On successful validation, log `"Login successful"` and reset the form

---

**✅ Solution:**

**HTML:**
```html
<form id="login-form">
  <div>
    <label for="username">Username</label>
    <input type="text" id="username" autocomplete="off">
    <span class="error" id="username-error"></span>
  </div>

  <div>
    <label for="password">Password</label>
    <input type="password" id="password">
    <span class="error" id="password-error"></span>
  </div>

  <button type="submit">Log In</button>
</form>
```

**CSS:**
```css
.error { color: red; font-size: 0.8rem; display: block; margin-top: 2px; }
input.invalid { border: 1px solid red; }
input.valid   { border: 1px solid green; }
```

**JavaScript:**
```javascript
const form = document.querySelector("#login-form");

// ─── Helper functions ─────────────────────────
function setError(inputId, errorId, message) {
  const input = document.querySelector(`#${inputId}`);
  const error = document.querySelector(`#${errorId}`);
  input.classList.remove("valid");
  input.classList.add("invalid");
  error.textContent = message;
}

function setValid(inputId, errorId) {
  const input = document.querySelector(`#${inputId}`);
  const error = document.querySelector(`#${errorId}`);
  input.classList.remove("invalid");
  input.classList.add("valid");
  error.textContent = "";
}

// ─── Validation functions ─────────────────────
function validateUsername() {
  const value = document.querySelector("#username").value.trim();
  if (value === "") {
    setError("username", "username-error", "Username is required");
    return false;
  }
  if (value.length < 3) {
    setError("username", "username-error", "Username must be at least 3 characters");
    return false;
  }
  setValid("username", "username-error");
  return true;
}

function validatePassword() {
  const value = document.querySelector("#password").value;
  if (value === "") {
    setError("password", "password-error", "Password is required");
    return false;
  }
  if (value.length < 6) {
    setError("password", "password-error", "Password must be at least 6 characters");
    return false;
  }
  setValid("password", "password-error");
  return true;
}

// ─── Form submit ──────────────────────────────
form.addEventListener("submit", (e) => {
  e.preventDefault();

  // Run all validations and collect results
  const usernameOk = validateUsername();
  const passwordOk = validatePassword();

  // Only proceed if ALL validations passed
  if (usernameOk && passwordOk) {
    console.log("Login successful!");
    form.reset();
    // Remove valid classes after reset
    document.querySelectorAll("input").forEach(i => i.classList.remove("valid"));
  }
});

// Real-time feedback when user leaves a field
document.querySelector("#username").addEventListener("blur", validateUsername);
document.querySelector("#password").addEventListener("blur", validatePassword);
```

**Why call all validations separately and store their results?**
```javascript
// ❌ Short-circuit evaluation stops at the first failure
if (validateUsername() && validatePassword()) { ... }
// If username fails, validatePassword() never runs,
// so the password field never shows its error.

// ✅ Store results — both run regardless
const usernameOk = validateUsername();
const passwordOk = validatePassword();
if (usernameOk && passwordOk) { ... }
```

---

### Exercise 11.2 — Password Strength Meter

**🎯 Challenge:**
Add a real-time password strength indicator that shows:
- **Weak** (red) — less than 8 characters
- **Medium** (orange) — 8+ characters with at least one number
- **Strong** (green) — 8+ characters with a number AND an uppercase letter

---

**✅ Solution:**

**HTML (add inside the password div):**
```html
<div id="strength-bar" class="strength-bar"></div>
<p id="strength-text"></p>
```

**CSS:**
```css
.strength-bar {
  height: 6px;
  border-radius: 3px;
  margin-top: 6px;
  transition: width 0.3s, background 0.3s;
  width: 0;
}
.weak   { background: red;    width: 33%; }
.medium { background: orange; width: 66%; }
.strong { background: green;  width: 100%; }
```

**JavaScript:**
```javascript
const passwordInput = document.querySelector("#password");
const strengthBar  = document.querySelector("#strength-bar");
const strengthText = document.querySelector("#strength-text");

passwordInput.addEventListener("input", () => {
  const value = passwordInput.value;

  // Define the criteria
  const hasMinLength  = value.length >= 8;
  const hasNumber     = /\d/.test(value);       // \d matches any digit
  const hasUppercase  = /[A-Z]/.test(value);    // [A-Z] matches any uppercase letter

  // Determine strength level
  let strength;
  if (!hasMinLength) {
    strength = "weak";
  } else if (hasMinLength && hasNumber && hasUppercase) {
    strength = "strong";
  } else if (hasMinLength && hasNumber) {
    strength = "medium";
  } else {
    strength = "weak";
  }

  // Update the UI
  strengthBar.className = `strength-bar ${strength}`; // Reset + set new class
  strengthText.textContent = strength.charAt(0).toUpperCase() + strength.slice(1);
  strengthText.style.color = strength === "weak" ? "red" : strength === "medium" ? "orange" : "green";
});
```

**How do regex work here?**
- `/\d/` — a pattern that matches any digit (`0-9`). `.test(value)` returns `true` if the pattern is found anywhere in the string.
- `/[A-Z]/` — matches any uppercase letter.

Think of regex as a "does this string contain...?" question. `.test()` answers yes/no.

---

<a name="unit-12"></a>
## Unit 12 — Async JavaScript & Fetch

---

### Exercise 12.1 — Delayed Messages

**🎯 Challenge:**
Without using `alert()`, build a page that:
1. Shows a "Welcome!" message immediately
2. After 2 seconds, shows "The page has been loaded for 2 seconds."
3. After that, shows a countdown from 5 to 0 (one number per second)
4. When it reaches 0, shows "Time's up!"

---

**✅ Solution:**

**HTML:**
```html
<p id="message">Welcome!</p>
<p id="countdown"></p>
```

**JavaScript:**
```javascript
const message = document.querySelector("#message");
const countdownEl = document.querySelector("#countdown");

// 1. Immediate message is already in the HTML

// 2. After 2 seconds
setTimeout(() => {
  message.textContent = "The page has been loaded for 2 seconds.";

  // 3. Start countdown after the 2-second message
  let count = 5;
  countdownEl.textContent = count;

  const interval = setInterval(() => {
    count--;
    countdownEl.textContent = count;

    if (count === 0) {
      clearInterval(interval); // Stop the interval
      countdownEl.textContent = "Time's up!";
    }
  }, 1000); // Every 1000ms = 1 second

}, 2000); // Wait 2000ms = 2 seconds
```

**How do `setTimeout` and `setInterval` fit together?**
`setTimeout` runs once after a delay. `setInterval` runs repeatedly at an interval. Here we **nest** a `setInterval` inside a `setTimeout` — the countdown only starts after the 2-second message appears. This is async code coordinated through callbacks.

---

### Exercise 12.2 — Fetch a User Profile

**🎯 Challenge:**
Using the free API `https://jsonplaceholder.typicode.com/users/1`, fetch a user and display:
- Name
- Email
- Phone
- Company name (it's nested: `user.company.name`)

Show a "Loading..." message while fetching, and an error message if the fetch fails.

---

**✅ Solution:**

**HTML:**
```html
<button id="load-btn">Load User Profile</button>
<div id="profile">
  <!-- Content will be injected here -->
</div>
```

**JavaScript:**
```javascript
const loadBtn = document.querySelector("#load-btn");
const profile = document.querySelector("#profile");

loadBtn.addEventListener("click", async () => {
  // Disable button and show loading state
  loadBtn.disabled = true;
  loadBtn.textContent = "Loading...";
  profile.innerHTML = "<p>Fetching profile...</p>";

  try {
    // Step 1: Make the HTTP request
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");

    // Step 2: Check if the server responded with an error
    if (!response.ok) {
      throw new Error(`Server error: ${response.status}`);
    }

    // Step 3: Parse the JSON body
    const user = await response.json();

    // Step 4: Display the data
    profile.innerHTML = `
      <h2>${user.name}</h2>
      <p><strong>Email:</strong> ${user.email}</p>
      <p><strong>Phone:</strong> ${user.phone}</p>
      <p><strong>Company:</strong> ${user.company.name}</p>
    `;
  } catch (error) {
    // This runs if fetch failed OR if response.ok was false
    profile.innerHTML = `<p style="color:red">Error: ${error.message}</p>`;
  } finally {
    // This ALWAYS runs — restore button state
    loadBtn.disabled = false;
    loadBtn.textContent = "Load User Profile";
  }
});
```

**The `try / catch / finally` structure:**
- `try` — attempt the async operations
- `catch` — handle any error (network error, bad JSON, or our thrown Error)
- `finally` — cleanup that runs whether it succeeded or failed (re-enabling the button)

Always restore UI state in `finally`, not in `try` — because if an error occurs, the code in `try` after the error never runs.

---

### Exercise 12.3 — Fetch a List and Render It

**🎯 Challenge:**
Fetch all 10 users from `https://jsonplaceholder.typicode.com/users` and render them as cards showing name, email, and city (`user.address.city`). Add a search input that filters the visible cards in real-time.

---

**✅ Solution:**

**HTML:**
```html
<input type="text" id="search" placeholder="Search by name...">
<div id="users-grid"></div>
```

**CSS:**
```css
#users-grid { display: flex; flex-wrap: wrap; gap: 16px; margin-top: 16px; }
.user-card {
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 16px;
  width: 200px;
}
.user-card h3 { margin: 0 0 8px; font-size: 1rem; }
.user-card p  { margin: 0; color: #6b7280; font-size: 0.85rem; }
.hidden { display: none; }
```

**JavaScript:**
```javascript
const grid = document.querySelector("#users-grid");
const searchInput = document.querySelector("#search");

// Fetch users when the page loads
async function loadUsers() {
  grid.innerHTML = "<p>Loading users...</p>";

  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!response.ok) throw new Error("Failed to fetch users");
    const users = await response.json();
    renderUsers(users);
  } catch (error) {
    grid.innerHTML = `<p style="color:red">${error.message}</p>`;
  }
}

// Render an array of users to the DOM
function renderUsers(users) {
  grid.innerHTML = ""; // Clear previous content

  users.forEach(user => {
    const card = document.createElement("div");
    card.className = "user-card";
    card.dataset.name = user.name.toLowerCase(); // Store for filtering

    card.innerHTML = `
      <h3>${user.name}</h3>
      <p>${user.email}</p>
      <p>📍 ${user.address.city}</p>
    `;

    grid.appendChild(card);
  });
}

// Filter cards by name as user types
searchInput.addEventListener("input", () => {
  const query = searchInput.value.toLowerCase().trim();
  const cards = document.querySelectorAll(".user-card");

  cards.forEach(card => {
    const name = card.dataset.name; // Use stored lowercase name
    const matches = name.includes(query);
    card.classList.toggle("hidden", !matches);
    // classList.toggle(class, condition) — adds class if condition is false
  });
});

// Start the app
loadUsers();
```

**`classList.toggle(className, force)`:**
The second argument to `toggle` is a **force** parameter — if `true`, the class is added; if `false`, it's removed. So `card.classList.toggle("hidden", !matches)` means: "add `hidden` if it does NOT match the search query."

---

<a name="unit-13"></a>
## Unit 13 — Mixed Challenges

These exercises combine multiple concepts. Work through them step by step.

---

### Exercise 13.1 — Character Frequency Counter

**🎯 Challenge:**
Build a page with a textarea. As the user types, display a sorted list of all characters and how many times each appears (ignoring spaces). Example: typing `"hello"` shows:
```
h: 1
e: 1
l: 2
o: 1
```

---

**💡 Steps to think through:**
1. How do you loop over the characters of a string?
2. How do you count how many times each character appears? (Think about an object where each key is a character.)
3. How do you sort the result?

---

**✅ Solution:**

```javascript
const textarea = document.querySelector("#text-input");
const output = document.querySelector("#frequency-output");

textarea.addEventListener("input", () => {
  const text = textarea.value.replace(/\s/g, ""); // Remove all whitespace

  // Step 1: Build a frequency map (object)
  const frequency = {};
  for (const char of text) {
    // If we've seen this character before, add 1. If not, start at 1.
    frequency[char] = (frequency[char] || 0) + 1;
  }
  // For "hello": { h:1, e:1, l:2, o:1 }

  // Step 2: Sort by count (descending) then by character (alphabetical)
  const sorted = Object.entries(frequency).sort((a, b) => {
    if (b[1] !== a[1]) return b[1] - a[1]; // Sort by count descending
    return a[0].localeCompare(b[0]);        // Alphabetical if counts are equal
  });

  // Step 3: Build and display the HTML
  if (sorted.length === 0) {
    output.innerHTML = "";
    return;
  }

  const html = sorted.map(([char, count]) => `<li>${char}: ${count}</li>`).join("");
  output.innerHTML = `<ul>${html}</ul>`;
});
```

**The frequency object pattern:**
`frequency[char] = (frequency[char] || 0) + 1`

- If `frequency["l"]` already exists: `(2 || 0) + 1 = 3`
- If `frequency["x"]` is `undefined`: `(undefined || 0) + 1 = 1`

This one-liner is a classic pattern for counting occurrences. Memorise it.

---

### Exercise 13.2 — Quote of the Day (with Fetch)

**🎯 Challenge:**
Build a "Quote of the Day" widget:
- Fetches a random quote from `https://api.quotable.io/random`
- Displays the quote text and author
- Has a "New Quote" button that fetches and shows another
- Shows a loading spinner (a simple `⏳` text) while fetching

---

**✅ Solution:**

**HTML:**
```html
<div id="quote-box">
  <p id="quote-text">Click the button to load a quote.</p>
  <p id="quote-author"></p>
</div>
<button id="new-quote-btn">✨ New Quote</button>
```

**JavaScript:**
```javascript
const quoteText   = document.querySelector("#quote-text");
const quoteAuthor = document.querySelector("#quote-author");
const newQuoteBtn = document.querySelector("#new-quote-btn");

async function fetchQuote() {
  // Show loading state
  quoteText.textContent = "⏳ Loading quote...";
  quoteAuthor.textContent = "";
  newQuoteBtn.disabled = true;

  try {
    const response = await fetch("https://api.quotable.io/random");
    if (!response.ok) throw new Error("Could not fetch quote");
    const data = await response.json();

    quoteText.textContent = `"${data.content}"`;
    quoteAuthor.textContent = `— ${data.author}`;
  } catch (error) {
    quoteText.textContent = "Failed to load a quote. Please try again.";
    quoteAuthor.textContent = "";
  } finally {
    newQuoteBtn.disabled = false;
  }
}

newQuoteBtn.addEventListener("click", fetchQuote);

// Load a quote on page load
fetchQuote();
```

---

### Exercise 13.3 — Local Storage Notes App

**🎯 Challenge:**
Build a notes app that:
- Has a textarea and a "Save Note" button
- Saves the note to `localStorage` when the button is clicked
- On page load, loads and displays any previously saved note
- Has a "Clear" button to delete the saved note

---

**💡 What is localStorage?**
`localStorage` is a simple key-value store in the browser that **persists across page refreshes**. Think of it as a tiny database that lives in the user's browser.

```javascript
localStorage.setItem("key", "value");  // Save
localStorage.getItem("key");           // Read → "value"
localStorage.removeItem("key");        // Delete
```

---

**✅ Solution:**

**HTML:**
```html
<textarea id="note" rows="8" cols="50" placeholder="Write your note here..."></textarea>
<br>
<button id="save-btn">💾 Save Note</button>
<button id="clear-btn">🗑 Clear</button>
<p id="status"></p>
```

**JavaScript:**
```javascript
const noteInput = document.querySelector("#note");
const saveBtn   = document.querySelector("#save-btn");
const clearBtn  = document.querySelector("#clear-btn");
const status    = document.querySelector("#status");

const NOTE_KEY = "my-saved-note"; // The key we use in localStorage

// Load any existing note when the page opens
function loadNote() {
  const saved = localStorage.getItem(NOTE_KEY);
  if (saved) {
    noteInput.value = saved;
    status.textContent = "Note loaded from storage.";
  }
}

// Save the current note
saveBtn.addEventListener("click", () => {
  const text = noteInput.value;
  localStorage.setItem(NOTE_KEY, text);
  status.textContent = `✅ Note saved at ${new Date().toLocaleTimeString()}`;
});

// Clear the saved note
clearBtn.addEventListener("click", () => {
  localStorage.removeItem(NOTE_KEY);
  noteInput.value = "";
  status.textContent = "Note cleared.";
});

// Run on startup
loadNote();
```

**Why a `NOTE_KEY` constant?**
The key name `"my-saved-note"` is used in three places (set, get, remove). If you type it as a raw string each time, a typo in one place creates a silent bug. By storing it in a constant, you only write it once — and your editor can autocomplete it everywhere else.

---

### Exercise 13.4 — Final Boss: Mini Weather Dashboard

**🎯 Challenge:**
Build a weather-themed dashboard that:
1. Asks the user to enter a city name
2. Uses the Open-Meteo geocoding API to get the city's coordinates:
   `https://geocoding-api.open-meteo.com/v1/search?name=CITYNAME&count=1`
3. Then uses the weather API to get current temperature:
   `https://api.open-meteo.com/v1/forecast?latitude=LAT&longitude=LON&current_weather=true`
4. Displays the temperature and weather code (0 = clear, 1-3 = partly cloudy, etc.)
5. Handles errors (city not found, network error)

> These are completely **free APIs** with no API key required!

---

**✅ Solution:**

**HTML:**
```html
<div class="weather-app">
  <h1>🌤 Weather App</h1>
  <div class="search-row">
    <input type="text" id="city-input" placeholder="Enter a city..." />
    <button id="search-btn">Search</button>
  </div>
  <div id="result"></div>
</div>
```

**JavaScript:**
```javascript
const cityInput = document.querySelector("#city-input");
const searchBtn = document.querySelector("#search-btn");
const result    = document.querySelector("#result");

// Map weather codes to human-readable descriptions
function getWeatherDescription(code) {
  if (code === 0)           return "☀️ Clear sky";
  if (code <= 3)            return "⛅ Partly cloudy";
  if (code <= 9)            return "🌫 Fog";
  if (code <= 19)           return "🌦 Light rain";
  if (code <= 29)           return "🌧 Rain";
  if (code <= 39)           return "❄️ Snow";
  if (code <= 49)           return "🌨 Snow showers";
  if (code <= 69)           return "🌨 Heavy snow";
  return "⛈ Thunderstorm";
}

// Step 1: Get coordinates from a city name
async function getCoordinates(city) {
  const url = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1`;
  const response = await fetch(url);
  if (!response.ok) throw new Error("Geocoding service unavailable");
  const data = await response.json();

  if (!data.results || data.results.length === 0) {
    throw new Error(`City "${city}" not found`);
  }

  return {
    name: data.results[0].name,
    country: data.results[0].country,
    lat: data.results[0].latitude,
    lon: data.results[0].longitude
  };
}

// Step 2: Get weather from coordinates
async function getWeather(lat, lon) {
  const url = `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current_weather=true`;
  const response = await fetch(url);
  if (!response.ok) throw new Error("Weather service unavailable");
  const data = await response.json();
  return data.current_weather;
}

// Main function — orchestrates the two API calls
async function searchWeather() {
  const city = cityInput.value.trim();
  if (!city) return;

  // Loading state
  result.innerHTML = "<p>🔍 Searching...</p>";
  searchBtn.disabled = true;

  try {
    // Chain the two API calls
    const location = await getCoordinates(city);
    const weather  = await getWeather(location.lat, location.lon);

    const description = getWeatherDescription(weather.weathercode);

    result.innerHTML = `
      <div class="weather-card">
        <h2>${location.name}, ${location.country}</h2>
        <p class="temp">${weather.temperature}°C</p>
        <p class="desc">${description}</p>
        <p class="wind">💨 Wind: ${weather.windspeed} km/h</p>
      </div>
    `;
  } catch (error) {
    result.innerHTML = `<p class="error">❌ ${error.message}</p>`;
  } finally {
    searchBtn.disabled = false;
  }
}

// Trigger on button click or Enter key
searchBtn.addEventListener("click", searchWeather);
cityInput.addEventListener("keydown", (e) => {
  if (e.key === "Enter") searchWeather();
});
```

**What makes this solution good:**
- **Separated concerns** — `getCoordinates` and `getWeather` are separate functions, each doing one thing
- **Sequential async** — we `await` the first call, then use its result in the second call
- **Specific error handling** — throws meaningful errors so the UI can show helpful messages
- **`encodeURIComponent(city)`** — encodes special characters in the city name so the URL is valid (e.g., "New York" becomes "New%20York")
- **Loading/error/finally** — complete UI state management

---

## 🎓 Workbook Summary — What You've Practised

| Unit | Core Skills Drilled |
|---|---|
| 1–2 | `const`/`let`, data types, operators, type coercion |
| 3 | `if/else`, `switch`, ternary, truthy/falsy |
| 4 | `for`, `while`, `for...of`, `break`, `continue`, accumulators |
| 5 | Functions, arrow functions, closures, `.map()/.filter()/.reduce()` |
| 6–7 | Arrays, objects, destructuring, spread, `Object.entries()` |
| 8–9 | DOM selection, traversal, `textContent`, `classList`, `createElement` |
| 10 | `addEventListener`, event object, delegation, `closest()` |
| 11 | Form validation, error display, regex basics, guard clauses |
| 12 | `async/await`, `fetch`, `try/catch/finally`, loading states |
| 13 | Combining all concepts into real-world mini apps |

---

### 🧠 The Programming Mindset — Key Takeaways

1. **Break problems down.** Every complex feature is just small pieces combined. Start with the simplest possible version, then add features.
2. **Name things clearly.** Code is written once, read many times. A good name is documentation.
3. **State → Render.** Have a clear "source of truth" (your state variables), and a function that updates the DOM to reflect that state. Never sync the DOM to itself.
4. **Guard clauses early.** Check for edge cases and invalid input at the top of your functions, and `return` early. This keeps the "happy path" unindented and easy to read.
5. **Errors are information.** `try/catch` isn't optional in async code. Always tell the user when something goes wrong.
6. **Read error messages.** Browser console errors are specific and helpful. Read the full message and the line number before guessing.
7. **Small iterations.** Write a few lines, check the console, write more. Don't write 50 lines and then wonder why it's broken.

---

*JavaScript Fundamentals Exercise Workbook — Companion to Mini-Book 4*
*Web Development Crash Course Series*
