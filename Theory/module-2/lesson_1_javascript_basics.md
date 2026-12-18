# Lesson 1. JavaScript Basics: What is JS, Code Structure, Operators, Cycles, Conditional Expressions, Variables, Data Types

**Estimated time:** ~22m

## Summary

JavaScript has evolved from a simple scripting language into the backbone of modern web development. It powers 98% of all websites worldwide and runs seamlessly in all modern web browsers. This article covers the fundamental concepts that every JavaScript developer needs to master, from basic syntax to control structures that form the foundation of programming logic.

## Plan

* How to Run the Examples
* What is JavaScript?
* JavaScript Characteristics
* Code Structure
* Variables - var, let, const
* Data Types - Primitives
* Data Types - Objects
* Arithmetic Operators
* Assignment Operators
* Comparison Operators
* Logical Operators
* If Statement
* Ternary Operator
* For Loop
* While and Do-While Loops
* Loop Control - break and continue
* Common Beginner Mistakes
* Summary
* Practical Exercises
* Self-check Quiz

---

**Presentation:** [Open the lesson slides](https://docs.google.com/presentation/d/15WmJ-kd4XD_JjrBgyrY5hNRO2sGm2Rw6vYAXx1IdIS4/preview?slide=id.g367914c7a4b_0_28#slide=id.g367914c7a4b_0_28)

## Introduction

JavaScript has evolved from a simple scripting language into the backbone of modern web development. It powers 98% of all websites worldwide and runs seamlessly in all modern web browsers. This article covers the fundamental concepts that every JavaScript developer needs to master, from basic syntax to control structures that form the foundation of programming logic.

> ℹ️ **Info:** **In simple words:** a program is a recipe for the computer. **Variables** are labelled jars where you keep ingredients (data), **operators** are the actions you do with them (add, compare), **conditions** are "if the water boils, add pasta" decisions, and **loops** are "stir 10 times" repetitions.

### How to Run the Examples

Reading code is not enough — run every example and change it to see what happens. You have two easy options:

* **Browser console:** open any page in Chrome/Firefox, press **F12** (or `Ctrl+Shift+J` / `Cmd+Option+J` on Mac), open the **Console** tab, paste the code and press Enter (Chrome may ask you to type `allow pasting` the first time).
* **Node.js:** save the code to a file, e.g. `app.js`, and run `node app.js` in a terminal. How to install Node.js is described in **Before You Start**.

`console.log(value)` prints a value to the console — it is the main way to "see" what your code does. In the examples, a comment like `// 13` shows what will be printed. Run each example separately: some of them reuse the same variable names.

### What is JavaScript?

JavaScript is the most popular programming language in the world, with a monopoly in frontend web development. It serves as the primary language for creating dynamic user interfaces and user experiences, running in all modern web browsers and powering the vast majority of websites globally.

The language's success stems from its versatility and ease of use. Originally designed to add interactivity to web pages, JavaScript has grown into a full-stack development language that can run on servers (Node.js), mobile devices (React Native), and even desktop applications (Electron).

### JavaScript Characteristics

JavaScript is a dynamically typed, prototype-based, high-level programming language. These characteristics make it both powerful and flexible, though they also require developers to be mindful of potential pitfalls.

**Dynamic Typing**: Unlike statically typed languages (Java, C#, or TypeScript, which you will learn later), JavaScript does not fix a type for a variable. Types belong to values, and a variable can hold a value of any type at runtime (while the program is running). This means you can assign a string to a variable and later reassign it to a number without explicit type declarations.

```javascript
let variable = "Hello";  // String
variable = 42;           // Number
variable = true;         // Boolean
```

**Prototype-based**: JavaScript uses prototypal inheritance rather than classical (class-based) inheritance. *Inheritance* means one object can reuse the properties of another. (The `class` keyword exists in modern JavaScript, but under the hood it still works with prototypes.) Objects can inherit properties and methods from other objects through the prototype chain, providing a flexible object-oriented programming model.

**High-level**: JavaScript abstracts away low-level computer details, making it easier to write and understand code. You don't need to manage memory allocation manually (a *garbage collector* frees unused memory automatically) or work with pointers as you would in lower-level languages like C.

### Code Structure

JavaScript code consists of two fundamental building blocks: statements and expressions. Understanding the difference between these concepts is crucial for writing effective code.

**Statements** are instructions that perform actions. They control program flow and include constructs like `if`, `for`, `while`, and `function` declarations. Statements don't necessarily produce values but instead execute actions.

**Expressions** are code fragments that evaluate to a value. They can be as simple as a literal value (`42`) or as complex as a mathematical operation (`2 + 3 * 4`). Every expression produces a result that can be used in other expressions or statements.

```javascript
let age = 20;

// This is a statement (if)
if (age > 18) {
    console.log("Adult"); // Adult
}

// "2 + 3 * 4" is an expression: it evaluates to the value 14
// (the whole line is a declaration statement that stores this value)
let result = 2 + 3 * 4;
console.log(result); // 14
```

**Semicolons** (`;`) mark the end of a statement. They are mostly optional in JavaScript due to automatic semicolon insertion (ASI — the engine inserts them for you), but they're recommended for clarity and to avoid potential issues. **Comments** help document your code: use `//` for single-line comments and `/* */` for multi-line comments.

### Variables - var, let, const

Variables are containers that store data for use throughout your program. JavaScript offers three ways to declare variables, each with different scoping rules and mutability characteristics.

**var** is the original way to declare variables in JavaScript. It's function-scoped, meaning it's accessible throughout the entire function where it's declared, regardless of block boundaries (a *block* is code inside `{ }`, e.g. the body of an `if` or a loop). Variables declared with `var` can be both redeclared and reassigned. In modern code, avoid `var` — use `let` and `const`.

**let** was introduced in ES6 (ES2015, the big 2015 update of JavaScript) and provides block-scoping. Variables declared with `let` are only accessible within the block where they're declared (enclosed by curly braces). They can be reassigned but cannot be redeclared in the same scope.

**const** is also block-scoped but creates constants that cannot be reassigned or redeclared after initialization (and must get a value immediately). However, if the constant holds an object or array, the contents can still be modified — `const` protects the variable, not the value inside it.

**Hoisting**: declarations are processed before the code runs. A `var` variable can be used before its line and is `undefined` there. `let` and `const` also exist from the start of their block, but you cannot touch them before the declaration line — this zone is called the **Temporal Dead Zone (TDZ)**, and accessing it throws a `ReferenceError`.

**Rule of thumb:** use `const` by default, `let` when the value must change, and don't use `var`.

```javascript
var oldWay = "function scoped";
let modernWay = "block scoped";
const constant = "cannot change";

// var can be redeclared
var oldWay = "redeclared";

// let cannot be redeclared
// let modernWay = "error"; // SyntaxError

// const cannot be reassigned
// constant = "new value"; // TypeError: Assignment to constant variable.

// ...but the contents of a const object/array can change
const list = [1, 2];
list.push(3);
console.log(list); // [1, 2, 3]

// Hoisting
console.log(hoisted); // undefined (var is hoisted with the value undefined)
var hoisted = 5;
// console.log(inTdz); // ReferenceError: Cannot access 'inTdz' before initialization
// let inTdz = 5;
```

### Data Types - Primitives

JavaScript has seven primitive data types that represent basic values. Primitive types are immutable and passed by value, meaning when you assign a primitive to a variable, you're creating a copy of the value.

**Number** represents both integers and floating-point numbers (numbers with a decimal point), with JavaScript using a single number type for all numeric values including `Infinity`, `-Infinity`, and `NaN` (Not a Number — the result of an invalid math operation like `"abc" * 2`). Two famous surprises: `typeof NaN` is `"number"`, and `NaN === NaN` is `false` (use `Number.isNaN(value)` to check for it). Also, decimal fractions are stored approximately, so `0.1 + 0.2` gives `0.30000000000000004`, not `0.3` — for money, work in cents (integers).

**String** contains text data enclosed in single quotes (`'hi'`), double quotes (`"hi"`) or backticks (`` `hi` ``). Backtick strings are called **template literals**: they can span multiple lines and insert values with `${...}`, e.g. `` `Age: ${age}` ``. Strings are immutable, so operations that appear to modify them actually create new strings.

**Boolean** represents logical values `true` or `false` and is used in conditional statements and logical operations throughout JavaScript programs.

**Undefined** indicates that a variable has been declared but not assigned a value, and it's also the default return value of functions that don't explicitly return anything.

**Null** represents the intentional absence of any value and differs from `undefined` in that it's explicitly assigned to indicate "no value." Note a historical bug: `typeof null` returns `"object"`, even though `null` is a primitive. To check for null, use `value === null`.

**Symbol** is a unique identifier introduced in ES6 that is guaranteed to be unique and is often used as object property keys to avoid naming conflicts.

**BigInt** represents whole numbers of any size. A regular Number can store integers exactly only up to $2^{53} - 1$ (`Number.MAX_SAFE_INTEGER`, about 9 quadrillion) and down to $-(2^{53} - 1)$; beyond that it loses precision (`2 ** 53 + 1` gives `9007199254740992`). A BigInt is written with an `n` at the end: `9007199254740993n`. You cannot mix BigInt and Number in one operation (`1n + 1` throws a `TypeError`).

You can check the type of any value with the `typeof` operator.

```javascript
let age = 25;                    // Number
let name = "John";               // String
let isStudent = true;            // Boolean
let notAssigned;                 // Undefined
let empty = null;                // Null
let id = Symbol('id');           // Symbol
let big = 12345678901234567890n; // BigInt

console.log(typeof age);         // "number"
console.log(typeof name);        // "string"
console.log(typeof notAssigned); // "undefined"
console.log(typeof empty);       // "object"  (historical bug, null is a primitive!)
console.log(typeof big);         // "bigint"
console.log(0.1 + 0.2);          // 0.30000000000000004
```

### Data Types - Objects

Objects are collections of key-value pairs and represent the most flexible data type in JavaScript. Unlike primitives, objects are mutable and are stored and passed by reference: a variable holds a "link" to the object, so multiple variables can reference the same object, and a change made through one variable is visible through the other.

**Object** is a collection of properties where each property has a name (key) and a value, and objects can contain any type of data while serving as the foundation for more complex data structures.

**Array** is an ordered list of values indexed by numbers, and arrays are actually special types of objects with numeric keys and a `length` property.

**Function** is a reusable block of code that can be called with arguments, and functions are first-class objects in JavaScript that can be assigned to variables, passed as arguments, and returned from other functions.

**Date** represents a specific moment in time and provides methods for working with dates and times in JavaScript applications.

**RegExp** provides regular expressions for pattern matching in strings and offers powerful text processing capabilities for complex string operations.

```javascript
let person = {
    name: "Alice",
    age: 30,
    isActive: true
};

let numbers = [1, 2, 3, 4, 5];
let greet = function(name) {
    return "Hello " + name;
};

console.log(typeof person);         // "object"
console.log(typeof numbers);        // "object" (use Array.isArray(numbers) → true)
console.log(typeof greet);          // "function"
console.log(greet("Bob"));          // "Hello Bob"

// Objects are copied by reference
let samePerson = person;
samePerson.age = 31;
console.log(person.age);            // 31 — both variables point to one object
```

### Arithmetic Operators

Arithmetic operators perform mathematical calculations on numeric values and return numeric results. They form the foundation of all mathematical operations in JavaScript programs.

**Addition (+)** adds two numbers together, and the `+` operator can also concatenate (join) strings. If one operand is a string, the other is converted to a string too: `"5" + 3` gives `"53"`, while `"5" - 3` gives `2` (other math operators convert strings to numbers).

**Subtraction (-)** subtracts the second number from the first in mathematical operations.

**Multiplication (*)** multiplies two numbers together to produce their product.

**Division (/)** divides the first number by the second; there is no separate integer division, so `10 / 3` is `3.333...` (use `Math.floor(10 / 3)` to get `3`). Division by zero does not throw an error: `1 / 0` is `Infinity`, `-1 / 0` is `-Infinity`, and `0 / 0` is `NaN`.

**Modulus (%)** returns the remainder of division and is useful for determining if a number is even or odd.

**Exponentiation (`**`)** raises the first number to the power of the second and was introduced in ES2016.

```javascript
let a = 10, b = 3;

console.log(a + b);   // 13
console.log(a - b);   // 7
console.log(a * b);   // 30
console.log(a / b);   // 3.3333333333333335
console.log(a % b);   // 1
console.log(a ** b);  // 1000

console.log("5" + 3); // "53" (string concatenation!)
console.log("5" - 3); // 2
```

### Assignment Operators

Assignment operators assign values to variables and can perform operations simultaneously. These operators combine assignment with arithmetic operations, making code more concise.

**=** is the basic assignment operator that assigns the value on the right to the variable on the left.

**+=** is the add and assign operator that is equivalent to `x = x + value` for combining addition with assignment.

**-=** is the subtract and assign operator that is equivalent to `x = x - value` for combining subtraction with assignment.

**`*=**` is the multiply and assign operator that is equivalent to `x = x * value` for combining multiplication with assignment.

**/=** is the divide and assign operator that is equivalent to `x = x / value` for combining division with assignment.

**%=** is the modulus and assign operator that is equivalent to `x = x % value` for combining modulus with assignment.

```javascript
let x = 10;

x += 5;    // x = x + 5; x is now 15
x -= 3;    // x = x - 3; x is now 12
x *= 2;    // x = x * 2; x is now 24
x /= 4;    // x = x / 4; x is now 6
x %= 5;    // x = x % 5; x is now 1

// Increment and decrement (often used in loops)
x++;       // x = x + 1; x is now 2
x--;       // x = x - 1; x is now 1
console.log(x); // 1
```

### Comparison Operators

Comparison operators compare two values and return a boolean result. These operators are essential for conditional logic and decision-making in programs.

**== (Loose Equality)** compares values with type coercion by converting operands to the same type before comparison, which can lead to unexpected results.

**=== (Strict Equality)** compares values without type coercion, requiring both value and type to be the same for the comparison to return `true`.

**!= (Loose Inequality)** is the opposite of loose equality and performs type coercion during comparison.

**!== (Strict Inequality)** is the opposite of strict equality and does not perform type coercion during comparison.

**> (Greater Than)** returns `true` if the left operand is greater than the right operand. Numbers are compared numerically, but two strings are compared alphabetically, character by character: `"10" < "9"` is `true` because `"1"` comes before `"9"`.

**< (Less Than)** returns `true` if the left operand is less than the right operand in numerical comparison.

**>= (Greater Than or Equal)** returns `true` if the left operand is greater than or equal to the right operand in numerical comparison.

**<= (Less Than or Equal)** returns `true` if the left operand is less than or equal to the right operand in numerical comparison.

**Always prefer `===` and `!==`.** The coercion rules of `==` are hard to remember (`0 == ""` is `true`, `null == undefined` is `true`). The only common exception: `value == null` is a short way to check for "`null` or `undefined`".

```javascript
let a = 5, b = "5";

console.log(a == b);   // true (type coercion)
console.log(a === b);  // false (no type coercion)
console.log(a != b);   // false
console.log(a !== b);  // true
console.log(a > 3);    // true
console.log(a < 10);   // true

console.log("10" < "9");          // true (strings are compared alphabetically)
console.log(null == undefined);   // true
console.log(null === undefined);  // false
console.log(NaN === NaN);         // false (NaN is not equal even to itself)
```

### Logical Operators

Logical operators combine conditions to create complex logic and control program flow. They work not only with `true`/`false` but with any values, treating them as **truthy** or **falsy**. There are only a few **falsy** values: `false`, `0`, `-0`, `0n`, `""` (empty string), `null`, `undefined` and `NaN`. Everything else is **truthy** — including `"0"`, `"false"`, `[]` and `{}`.

**&& (Logical AND)** is "true" only if both operands are truthy. Technically it returns one of its operands, not necessarily a boolean: if the first operand is falsy, it returns the first operand without evaluating the second (this is called *short-circuit evaluation*); otherwise it returns the second operand.

**|| (Logical OR)** is "true" if at least one operand is truthy. If the first operand is truthy, it returns the first operand without evaluating the second (short-circuit); otherwise it returns the second operand. That's why `name || "Guest"` is often used for default values.

**?? (Nullish coalescing)** is similar to `||` but returns the right side only when the left side is `null` or `undefined`: `0 || 5` is `5`, but `0 ?? 5` is `0`.

**! (Logical NOT)** inverts the boolean value of its operand by converting truthy values to `false` and falsy values to `true`.

```javascript
let age = 20;
let hasLicense = true;

// AND: both conditions must be true
if (age >= 18 && hasLicense) {
    console.log("Can drive");
}

// OR: at least one condition must be true
if (age < 18 || !hasLicense) {
    console.log("Cannot drive");
}

// NOT: inverts the boolean
let isMinor = !(age >= 18);
console.log(isMinor); // false

// && and || return one of the operands
console.log("Alice" && "Bob"); // "Bob"
console.log(0 && "Bob");       // 0
console.log("" || "Guest");    // "Guest"
console.log(0 ?? 5);           // 0
```

### If Statement

The `if` statement executes code conditionally based on a boolean expression. Conditional statements are fundamental to programming logic, allowing programs to make decisions and execute different code paths.

**if** executes code when the condition evaluates to a truthy value, providing the basic conditional execution mechanism.

**else** executes code when the condition evaluates to a falsy value, providing an alternative execution path.

**else if** allows checking additional conditions when the previous conditions were false, enabling multiple condition checks.

**Nested if** statements can be placed inside other `if` statements to create complex decision trees for sophisticated logic.

```javascript
let score = 85;

if (score >= 90) {
    console.log("Grade: A");
} else if (score >= 80) {
    console.log("Grade: B");
} else if (score >= 70) {
    console.log("Grade: C");
} else {
    console.log("Grade: F");
}
```

### Ternary Operator

The ternary operator provides a concise way to write simple if-else statements. It's perfect for conditional assignments and can make code more readable when used appropriately.

**Syntax** follows the pattern `condition ? valueIfTrue : valueIfFalse` for concise conditional expressions.

The ternary operator returns `valueIfTrue` if the condition is truthy, otherwise it returns `valueIfFalse`. It can be nested for complex conditions and is often used for variable assignments.

```javascript
let age = 20;
let status = age >= 18 ? "adult" : "minor";
console.log(status); // "adult"

// Nested ternary (readable only for simple cases; otherwise use if/else)
let score = 85;
let grade = score >= 90 ? "A" :
           score >= 80 ? "B" :
           score >= 70 ? "C" : "F";
console.log(grade); // "B"

// Multi-line ternary with a template literal
let isLoggedIn = true;
let username = "Alice";
let message = isLoggedIn ?
    `Welcome back, ${username}!` :
    "Please log in";
console.log(message); // "Welcome back, Alice!"
```

### For Loop

The `for` loop repeats code a specific number of times with controlled iteration. It's ideal when you know exactly how many times you want to repeat an action and provides precise control over the loop variable.

**Initialization** sets the starting value of the loop variable before the loop begins execution.

**Condition** determines when to continue looping, with the loop continuing as long as this condition remains true.

**Increment** (usually `i++`, which means `i = i + 1`) modifies the loop variable after each iteration to progress toward the loop's termination condition.

**Body** contains the code to execute during each iteration of the loop.

```javascript
// Basic for loop
for (let i = 0; i < 5; i++) {
    console.log("Iteration:", i);
}

// Loop through array
let fruits = ["apple", "banana", "orange"];
for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}

// Countdown loop
for (let i = 10; i > 0; i--) {
    console.log(i);
}
```

### While and Do-While Loops

While loops repeat code while a condition is true, with different execution patterns. They're perfect when you don't know exactly how many iterations you need.

**while** checks the condition before each iteration, and if the condition is false initially, the loop body never executes.

**do-while** executes the loop body once and then checks the condition, ensuring the code runs at least once even if the condition is initially false.

**Use when** the number of iterations is unknown or depends on user input or external conditions that cannot be predetermined.

**Be careful** to always ensure the condition will eventually become false to avoid infinite loops that can crash the application.

```javascript
// While loop
let count = 0;
while (count < 5) {
    console.log("Count:", count);
    count++;
}

// Do-while loop
// Note: prompt() exists only in the browser (it shows an input dialog);
// in Node.js this example throws "ReferenceError: prompt is not defined".
let userInput;
do {
    userInput = prompt("Enter 'quit' to exit:");
    console.log("You entered:", userInput);
} while (userInput !== "quit");

// Repeat until condition
let number = 1;
while (number <= 100) {
    console.log(number); // 1, 2, 4, 8, 16, 32, 64
    number *= 2; // Double the number
}
```

### Loop Control - break and continue

`break` and `continue` provide fine-grained control over loop execution, allowing you to modify the normal flow of loops.

**break** exits the loop immediately regardless of the loop condition, and you should use `break` when you've found what you're looking for and don't need to continue iterating.

**continue** skips the rest of the current iteration and moves to the next iteration, and you should use `continue` when you want to skip certain iterations based on specific conditions.

```javascript
// Using break to find first even number
for (let i = 1; i <= 10; i++) {
    if (i % 2 === 0) {
        console.log("First even number:", i);
        break; // Exit loop
    }
}

// Using continue to skip odd numbers
for (let i = 1; i <= 10; i++) {
    if (i % 2 !== 0) {
        continue; // Skip odd numbers
    }
    console.log("Even number:", i);
}

// Break in while loop
let sum = 0;
let number = 1;
while (true) {
    sum += number;
    if (sum > 20) {
        break; // Exit when sum exceeds 20
    }
    number++;
}
console.log(sum, number); // 21 6  (1 + 2 + 3 + 4 + 5 + 6 = 21)
```

### Common Beginner Mistakes

* **Using `==` instead of `===`:** `0 == ""` is `true`, `0 === ""` is `false`. Always use `===`.
* **Adding a number to a string:** `"5" + 3` is `"53"`. Convert first: `Number("5") + 3` is `8`.
* **Expecting exact decimals:** `0.1 + 0.2 === 0.3` is `false`. Round the result (`(0.1 + 0.2).toFixed(2)` → `"0.30"`) or work with integers (cents).
* **Checking for `NaN` with `===`:** `x === NaN` is always `false`; use `Number.isNaN(x)`.
* **Using `=` in a condition:** `if (x = 5)` *assigns* 5 (always truthy). Compare with `if (x === 5)`.
* **Infinite loops:** forgetting `i++` in a `while` loop (`while (i < 5) { console.log(i); }`) never stops — the tab or terminal freezes (press `Ctrl+C` in a terminal).

### Summary

JavaScript fundamentals provide the foundation for web development. You've learned the essential building blocks of JavaScript programming, including variables that store data using `var`, `let`, or `const`, data types that include primitives and objects, operators that perform calculations and comparisons, conditional statements that make decisions, and loops that repeat code efficiently.

**Key Takeaways:**

* JavaScript is dynamic and flexible, allowing for rapid development
* Understanding data types prevents common bugs and improves code quality
* Operators enable complex logic and mathematical operations
* Control structures manage program flow and decision-making
* Practice builds programming intuition and problem-solving skills

These concepts form the foundation for everything else you'll learn in web development. Master these fundamentals, and you'll be well-prepared to tackle more advanced JavaScript topics and frameworks.

### Practical Exercises

#### Exercise 1: Simple Variable Practice

Create variables to store your name, age, and favorite color. Then display them in a sentence.

* **Solution**

```javascript
// Create variables
let name = "John";
let age = 25;
let favoriteColor = "blue";

// Display them
console.log(`My name is ${name}, I am ${age} years old, and my favorite color is ${favoriteColor}.`);
// My name is John, I am 25 years old, and my favorite color is blue.
```

#### Exercise 2: Basic Calculator

Create a simple calculator that adds two numbers and displays the result.

* **Solution**

```javascript
// Get two numbers
let number1 = 10;
let number2 = 5;

// Add them
let result = number1 + number2;

// Display result
console.log(`${number1} + ${number2} = ${result}`); // 10 + 5 = 15
```

#### Exercise 3: Even or Odd Checker

Write a program that checks if a number is even or odd and displays the result.

* **Solution**

```javascript
// Get a number
let number = 7;

// Check if even or odd
if (number % 2 === 0) {
    console.log(`${number} is even`);
} else {
    console.log(`${number} is odd`);
}
// 7 is odd
```

#### Exercise 4: Simple Loop

Write a program that counts from 1 to 5 and displays each number.

* **Solution**

```javascript
// Count from 1 to 5
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
// 1
// 2
// 3
// 4
// 5
```

#### Exercise 5: Greeting Function

Create a function that takes a name as input and returns a greeting message. (Functions are explained in detail in Lesson №2 — here you only need the basic form shown below.)

* **Solution**

```javascript
// Create greeting function
function greet(name) {
    return `Hello, ${name}!`;
}

// Use the function
console.log(greet("Alice")); // Hello, Alice!
console.log(greet("Bob"));   // Hello, Bob!
```

### Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

---

## Quiz 1: JavaScript Basics

**Estimated time:** ~7m

### 1. What happens when this code runs?

```javascript
console.log(a);
var a = 1;
console.log(b);
let b = 2;
```

- [ ] It prints undefined, then throws a ReferenceError
- [ ] It throws a ReferenceError before printing anything
- [ ] It prints undefined twice
- [ ] It prints 1, then 2

### 2. Which of the following values are treated as falsy in a condition? *(Select all that apply)*

- [ ] `"0"`
- [ ] `NaN`
- [ ] `null`
- [ ] `[]`
- [ ] `""` (empty string)

### 3. What will this code print?

```javascript
console.log("5" + 3 - 1);
```

- [ ] `52`
- [ ] `7`
- [ ] `"531"`
- [ ] `NaN`

### 4. What will this code print?

```javascript
let s = 0;
for (let i = 1; i <= 6; i++) {
  if (i % 3 === 0) continue;
  if (i === 5) break;
  s += i;
}
console.log(s);
```

- [ ] `12`
- [ ] `7`
- [ ] `21`
- [ ] `10`

### 5. What will this code print?

```javascript
const x = 0;
const a = x || 10;
const b = x ?? 10;
console.log(a, b);
```

- [ ] `10 0`
- [ ] `10 10`
- [ ] `0 0`
- [ ] `0 10`

### 6. What will this code print?

```javascript
console.log(typeof null, typeof NaN);
```

- [ ] `null number`
- [ ] `object number`
- [ ] `null NaN`
- [ ] `object undefined`

### 7. Given `const arr = [1, 2];` which of the following statements run WITHOUT throwing an error? *(Select all that apply)*

- [ ] `arr = [3];`
- [ ] `arr.push(3);`
- [ ] `const arr2;`
- [ ] `arr[0] = 10;`