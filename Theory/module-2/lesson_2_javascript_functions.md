# Lesson 2. JavaScript Functions: Function Declaration and Function Expression, Arrow Functions, Parameters

## Summary

Functions are the building blocks of JavaScript programming. They allow you to write code once and use it multiple times, making your programs more organized, readable, and maintainable. This article covers everything you need to know about JavaScript functions, from basic declarations to advanced concepts like higher-order functions and modern ES6+ syntax (ES6, also called ES2015, is the big 2015 update of JavaScript that added `let`, `const`, arrow functions and much more).

## Plan

- What are Functions?
- Function Declaration
- Function Expression
- Arrow Functions
- Function Parameters
- Default Parameters
- Rest Parameters
- Return Statement
- Function Scope
- Higher-Order Functions
- Array Methods with Functions
- Function Best Practices
- Common Beginner Mistakes
- Summary
- Practical Exercises
- Self-check Quiz

## Introduction

Functions are the building blocks of JavaScript programming. They allow you to write code once and use it multiple times, making your programs more organized, readable, and maintainable. This article covers everything you need to know about JavaScript functions, from basic declarations to advanced concepts like higher-order functions and modern ES6+ syntax (ES6, also called ES2015, is the big 2015 update of JavaScript that added `let`, `const`, arrow functions and much more).

> **In simple words:** a function is like a coffee machine. You put something in (**arguments**: beans, water), it does its job (the **function body**), and gives you a result (the **return value**: coffee). You build the machine once and use it as many times as you want.

### What are Functions?

Functions are reusable blocks of code that perform specific tasks. They are fundamental to JavaScript programming and enable you to create modular, maintainable code. Functions accept input through parameters, process that input, and can return output values.

**Key Characteristics:**

- **Reusable code blocks** enable you to write once and use many times, reducing code duplication and improving maintainability
- **Accept input** through parameters that allow functions to receive data and work with different values dynamically
- **Return output** using return statements that allow functions to send data back to the calling code
- **Can be called multiple times** to execute the same logic with different inputs, making code more efficient and organized
- **Help organize complex programs** by breaking down large problems into smaller, manageable pieces that are easier to understand and debug

Functions are first-class citizens (*first-class* = treated like any other value) in JavaScript, meaning they can be assigned to variables, passed as arguments to other functions, and returned from functions. This flexibility makes JavaScript a powerful language for functional programming patterns.

### Function Declaration

Function declarations define functions with a name and can be called before they're defined due to hoisting. This is the traditional way to create functions in JavaScript and remains widely used.

**Key Features:**

- Uses the `function` keyword
- Has a descriptive name
- Can be called before definition (hoisting)
- Traditional JavaScript syntax
- Creates a named function in the current scope

```javascript
// Can be called before definition due to hoisting
console.log(greet("Alice")); // "Hello, Alice!"

// Function declaration
function greet(name) {
  return "Hello, " + name + "!";
}

// Function with multiple parameters
function add(a, b) {
  return a + b;
}

let result = add(5, 3);
console.log(result); // 8

// Function with complex logic
function calculateArea(length, width) {
  if (length <= 0 || width <= 0) {
    return "Invalid dimensions";
  }
  return length * width;
}

console.log(calculateArea(10, 5)); // 50
console.log(calculateArea(-1, 5)); // "Invalid dimensions"
```

Function declarations are hoisted: before running the code, the JavaScript engine registers all function declarations of a scope, so it works *as if* they were moved to the top (the code itself is not physically moved). This allows you to call a function before it's defined in your code, though it's generally better practice to define functions before using them for clarity.

### Function Expression

Function expressions create functions and assign them to variables. Unlike declarations, function expressions cannot be called before the line where they are defined: only the variable is hoisted, not the function. With `const`/`let` you get `ReferenceError: Cannot access 'greet' before initialization`, with `var` — `TypeError: greet is not a function` (the variable is still `undefined`). They're often used for callbacks and when you need to conditionally create functions.

**Key Features:**

- Assigned to variables
- Cannot be called before definition (only the variable is hoisted, not the function)
- Can be anonymous or named
- Often used for callbacks (a *callback* is a function you pass to another function so that it calls it later)
- Can be created conditionally or passed around as values

```javascript
// Function expression
const greet = function(name) {
    return "Hello, " + name + "!";
};

// Must be defined before calling
console.log(greet("Bob")); // "Hello, Bob!"

// Anonymous function
const multiply = function(x, y) {
    return x * y;
};

// Named function expression (the name "fact" is visible only inside the function)
const factorial = function fact(n) {
    if (n <= 1) return 1;
    return n * fact(n - 1);
};
console.log(factorial(5)); // 120

// Function as callback
setTimeout(function() {
    console.log("Delayed message");
}, 1000);

// Conditional function creation
const userPreference = "add";
let operation;
if (userPreference === "add") {
    operation = function(a, b) { return a + b; };
} else {
    operation = function(a, b) { return a * b; };
}
console.log(operation(2, 3)); // 5
// After 1 second: "Delayed message"
```

Function expressions are particularly useful when you need to pass functions as arguments to other functions, create functions conditionally, or when you want to avoid polluting the global scope with function names.

### Arrow Functions

Arrow functions provide a concise syntax for writing functions and were introduced in ES6. They have shorter syntax and different behavior with the `this` keyword, making them popular for array methods and callbacks.

**Key Features:**

- Shorter, more concise syntax
- No `function` keyword needed
- Implicit return for single expressions
- Different `this` behavior (lexical binding)
- Cannot be used as constructors (with `new`)
- Like function expressions, cannot be called before definition

```javascript
// Traditional function
const add = function(a, b) {
    return a + b;
};

// Arrow function equivalent
const addArrow = (a, b) => a + b;
console.log(add(2, 3), addArrow(2, 3)); // 5 5

// Single parameter (no parentheses needed)
const square = x => x * x;

// No parameters (parentheses required)
const greet = () => "Hello World!";

// Multiple statements (braces and return required)
const calculate = (x) => {
    let result = x * 2;
    return result + 10;
};
console.log(calculate(5)); // 20

// Returning an object: wrap it in parentheses,
// otherwise { } is treated as the function body
const makeUser = (name) => ({ name: name });
console.log(makeUser("Bob")); // { name: "Bob" }

// Arrow functions with array methods
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(x => x * 2);
const evens = numbers.filter(x => x % 2 === 0);
const sum = numbers.reduce((total, x) => total + x, 0);
console.log(doubled, evens, sum); // [2, 4, 6, 8, 10] [2, 4] 15

// Arrow function as callback
setTimeout(() => {
    console.log("Arrow function callback"); // printed after 1 second
}, 1000);
```

Arrow functions are particularly useful with array methods like `map`, `filter`, and `reduce`, where the concise syntax makes the code more readable. However, they cannot be used as constructors and don't have their own `this` context, which can be either an advantage or disadvantage depending on the use case.

**What is `this`?** Inside a regular function called as a method (`user.greet()`), `this` is the object before the dot. An arrow function has no `this` of its own — it takes `this` from the surrounding code (*lexical* `this`). That's why arrow functions are a bad choice for object methods, but a good choice for callbacks inside methods:

```javascript
const user = {
    name: "Alice",
    regularGreet: function() {
        return `Hi, I'm ${this.name}`; // this = user
    },
    arrowGreet: () => {
        return `Hi, I'm ${this.name}`; // this is NOT user here!
    },
    delayedGreet() {
        // the arrow callback takes `this` from delayedGreet, i.e. user
        setTimeout(() => console.log(`Later: ${this.name}`), 100);
    }
};

console.log(user.regularGreet()); // "Hi, I'm Alice"
console.log(user.arrowGreet());   // "Hi, I'm undefined" (in a browser: "Hi, I'm ")
user.delayedGreet();              // "Later: Alice"
```

### Function Parameters

Parameters allow functions to accept input values when called. They act like placeholders that receive actual values (arguments) when the function is invoked, making functions flexible and reusable with different data. **Parameter** = the name in the function definition (`name` in `function greet(name)`); **argument** = the actual value you pass (`"Alice"` in `greet("Alice")`).

**Key Concepts:**

- Define what input the function expects
- Can have default values
- Can accept any number of arguments
- Can use rest parameters for multiple arguments
- Parameters are function-scoped

```javascript
// Basic parameters
function greet(name, age) {
    return `Hello ${name}, you are ${age} years old`;
}

// Function with multiple parameters
function createUser(name, email, role, isActive) {
    return {
        name: name,
        email: email,
        role: role,
        isActive: isActive
    };
}

// Parameters with validation
function divide(a, b) {
    if (typeof a !== 'number' || typeof b !== 'number') {
        return "Both arguments must be numbers";
    }
    if (b === 0) {
        return "Cannot divide by zero";
    }
    return a / b;
}

// Calling functions with arguments
console.log(greet("Alice", 25)); // "Hello Alice, you are 25 years old"
console.log(createUser("Bob", "bob@email.com", "admin", true));
// { name: "Bob", email: "bob@email.com", role: "admin", isActive: true }
console.log(divide(10, 2)); // 5

// Missing arguments become undefined, extra arguments are ignored
console.log(greet("Alice")); // "Hello Alice, you are undefined years old"
```

Parameters make functions flexible by allowing them to work with different data. The number of arguments passed to a function doesn't have to match the number of parameters, though it's generally good practice to match them for clarity.

### Default Parameters

Default parameters provide fallback values when arguments are not provided or when `undefined` is passed. This feature makes functions more robust by handling missing arguments gracefully.

**Key Features:**

- Provide fallback values for missing arguments
- Used when argument is `undefined` or not provided (but **not** for `null`: `greet(null)` gives `"Hello, null!"`)
- Can use expressions as defaults
- Make functions more flexible and user-friendly
- Evaluated every time the function is called

```javascript
// Simple default values
function greet(name = "Guest") {
    return `Hello, ${name}!`;
}

// Multiple default parameters
function createProfile(name, age = 0, city = "Unknown") {
    return { name, age, city };
}

// Default value used in a calculation
function calculateTax(amount, rate = 0.1) {
    return amount * rate;
}

// Default using other parameters
function createUser(name, role = "user", permissions = role === "admin" ? ["read", "write"] : ["read"]) {
    return { name, role, permissions };
}

// Default with function call
function logMessage(message, timestamp = new Date().toISOString()) {
    console.log(`[${timestamp}] ${message}`);
}

// Using defaults
console.log(greet()); // "Hello, Guest!"
console.log(greet("Alice")); // "Hello, Alice!"
console.log(createProfile("Bob")); // { name: "Bob", age: 0, city: "Unknown" }
console.log(calculateTax(100)); // 10
console.log(createUser("Admin", "admin")); // { name: "Admin", role: "admin", permissions: ["read", "write"] }
logMessage("Server started"); // [2026-10-05T10:00:00.000Z] Server started (current time)
```

Default parameters are evaluated every time the function is called, which means they can use dynamic values like the current time or other function calls. This makes them very powerful for creating flexible APIs.

### Rest Parameters

Rest parameters collect multiple arguments into an array (the "rest" of the arguments), allowing functions to accept an indefinite number of arguments. The rest parameter syntax uses three dots (`...`) and must be the last parameter in the function.

**Key Features:**

- Collects multiple arguments into an array
- Must be the last parameter
- Creates a real array (not array-like object)
- Useful for flexible functions
- Can be combined with regular parameters

```javascript
// Rest parameter collects all arguments
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

// Mix regular and rest parameters
function createMessage(greeting, ...names) {
    return `${greeting} ${names.join(", ")}!`;
}

// Rest with arrow function
const multiply = (...nums) => nums.reduce((total, num) => total * num, 1);

// Rest parameters with validation
function findMax(...numbers) {
    if (numbers.length === 0) {
        return "No numbers provided";
    }
    return Math.max(...numbers);
}

// Rest parameters for flexible logging
function log(level, ...messages) {
    const timestamp = new Date().toISOString();
    console.log(`[${timestamp}] [${level.toUpperCase()}]`, ...messages);
}

// Usage examples
console.log(sum(1, 2, 3, 4)); // 10
console.log(createMessage("Hello", "Alice", "Bob", "Charlie")); // "Hello Alice, Bob, Charlie!"
console.log(multiply(2, 3, 4)); // 24
console.log(findMax(10, 5, 8, 3, 15)); // 15
log("info", "User logged in", "Session started");
// [2026-10-05T10:00:00.000Z] [INFO] User logged in Session started
```

Note: `...` in `Math.max(...numbers)` is the **spread** operator — the opposite of rest: it "unpacks" an array into separate arguments.

Rest parameters are particularly useful when you need to create functions that can handle varying numbers of arguments, such as utility functions, logging functions, or functions that need to process multiple items.

### Return Statement

The return statement sends a value back from a function to the caller. Every function can return a value, and if no return is specified, the function returns `undefined`. Return statements also immediately exit the function.

**Key Features:**

- Sends value back to caller
- Immediately exits function execution
- Returns `undefined` if no return statement
- Can return any data type
- Can have multiple return statements
- The returned value must start on the same line as `return`: `return` followed by a line break returns `undefined` (automatic semicolon insertion)

```javascript
// Function with return
function add(a, b) {
    return a + b;
}

// Multiple return statements
function getGrade(score) {
    if (score >= 90) return "A";
    if (score >= 80) return "B";
    if (score >= 70) return "C";
    if (score >= 60) return "D";
    return "F";
}

// Early return for error handling
function divide(a, b) {
    if (b === 0) return "Cannot divide by zero";
    if (typeof a !== 'number' || typeof b !== 'number') {
        return "Both arguments must be numbers";
    }
    return a / b;
}

// Function returning an object
function createPerson(name, age) {
    return {
        name: name,
        age: age,
        greet: function() {
            return `Hello, I'm ${this.name}`;
        }
    };
}

// Function returning a function
function createCounter() {
    let count = 0;
    return function() {
        count++;
        return count;
    };
}

// No return (returns undefined)
function logMessage(msg) {
    console.log(msg);
    // No return statement
}

// Usage
let result = add(5, 3); // 8
let grade = getGrade(85); // "B"
let person = createPerson("Alice", 30);
console.log(person.greet()); // "Hello, I'm Alice"
let counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(logMessage("Hi")); // prints "Hi", then undefined
```

Return statements are essential for creating functions that produce useful output. They allow functions to communicate results back to the calling code, making functions truly useful and reusable.

### Function Scope

Functions create their own scope for variables and parameters. Scope determines where variables can be accessed, and understanding scope is crucial for avoiding bugs and writing maintainable code.

**Key Concepts:**

- Parameters are function-scoped
- Variables declared inside function are local
- Cannot access local variables from outside
- Each function call gets its own scope
- Functions can access variables from outer scopes

```javascript
let globalVar = "I'm global";

function myFunction(param) {
    let localVar = "I'm local";
    console.log(globalVar); // Can access global
    console.log(param); // Can access parameter
    console.log(localVar); // Can access local

    // Nested function
    function innerFunction() {
        let innerVar = "I'm in inner function";
        console.log(globalVar); // Can access global
        console.log(param); // Can access outer function parameter
        console.log(localVar); // Can access outer function local variable
        console.log(innerVar); // Can access own local variable
    }

    innerFunction();
}

myFunction("Hello");

// These will cause errors:
// console.log(param); // ReferenceError: param is not defined
// console.log(localVar); // ReferenceError: localVar is not defined

// Each function call gets its own scope
function counter() {
    let count = 0;
    return function() {
        count++;
        return count;
    };
}

let counter1 = counter();
let counter2 = counter();
console.log(counter1()); // 1
console.log(counter1()); // 2
console.log(counter2()); // 1 (separate scope)
```

Function scope creates a private space for each function's logic, preventing variables from interfering with each other and making code more predictable and maintainable.

The `counter` example shows a **closure**: the inner function "remembers" the variables of the function where it was created (`count`), even after the outer function has finished. Each call of `counter()` creates a new, separate `count`.

**Classic trap — `var` in loops:** `var` is function-scoped, so all callbacks share one variable; `let` creates a new variable for each iteration.

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log("var:", i), 0); // var: 3, var: 3, var: 3
}
for (let j = 0; j < 3; j++) {
    setTimeout(() => console.log("let:", j), 0); // let: 0, let: 1, let: 2
}
```

### Higher-Order Functions

Higher-order functions are functions that take other functions as arguments or return functions. These functions are powerful tools for functional programming and allow you to write more flexible and reusable code.

**Key Features:**

- Accept functions as parameters
- Return functions
- Enable functional programming patterns
- Make code more flexible and reusable
- Allow for function composition

```javascript
// Function that takes another function as parameter
function repeat(times, action) {
    for (let i = 0; i < times; i++) {
        action(i);
    }
}

// Function that returns a function
function createMultiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

// Function that both takes and returns functions
function withLogging(fn) {
    return function(...args) {
        console.log(`Calling function with arguments:`, args);
        const result = fn(...args);
        console.log(`Function returned:`, result);
        return result;
    };
}

// Higher-order function for array processing
function processArray(array, processor) {
    const result = [];
    for (let i = 0; i < array.length; i++) {
        result.push(processor(array[i], i, array));
    }
    return result;
}

// Usage examples
repeat(3, (i) => console.log(`Iteration ${i}`));

const double = createMultiplier(2);
const triple = createMultiplier(3);
console.log(double(5)); // 10
console.log(triple(5)); // 15

const loggedAdd = withLogging((a, b) => a + b);
loggedAdd(3, 4);
// Calling function with arguments: [3, 4]
// Function returned: 7

const numbers = [1, 2, 3, 4, 5];
const squared = processArray(numbers, x => x * x);
console.log(squared); // [1, 4, 9, 16, 25]
```

Higher-order functions enable powerful patterns like function composition, partial application, and callback-based programming, making JavaScript code more expressive and maintainable.

### Array Methods with Functions

Many array methods accept functions as arguments for powerful data manipulation. These methods are higher-order functions that make working with arrays much more elegant and functional.

**Key Array Methods:**

- **map** transforms each element into a new value, creating a new array with the transformed elements
- **filter** selects elements that meet specific criteria, returning a new array with only the elements that pass the test
- **reduce** combines elements into a single value by applying a function to each element and accumulating the result
- **forEach** executes a function for each element in the array without creating a new array (it always returns `undefined`, so use `map` when you need the results)
- **find** finds the first element that meets the specified criteria and returns that element
- **some** checks if any element meets the specified criteria and returns true if at least one element passes the test
- **every** checks if all elements meet the specified criteria and returns true only if every element passes the test

```javascript
let numbers = [1, 2, 3, 4, 5];
let people = [
    { name: "Alice", age: 25, city: "New York" },
    { name: "Bob", age: 30, city: "London" },
    { name: "Charlie", age: 35, city: "Paris" }
];

// map - transform each element
let doubled = numbers.map(x => x * 2);
let names = people.map(person => person.name);
console.log(doubled); // [2, 4, 6, 8, 10]
console.log(names); // ["Alice", "Bob", "Charlie"]

// filter - select elements that meet criteria
let evens = numbers.filter(x => x % 2 === 0);
let adults = people.filter(person => person.age >= 30);
console.log(evens); // [2, 4]
console.log(adults); // [{ name: "Bob", age: 30, city: "London" }, { name: "Charlie", age: 35, city: "Paris" }]

// reduce - combine elements into single value
let sum = numbers.reduce((total, x) => total + x, 0);
let totalAge = people.reduce((sum, person) => sum + person.age, 0);
console.log(sum); // 15
console.log(totalAge); // 90

// forEach - execute function for each element
numbers.forEach(x => console.log(x * x)); // 1, 4, 9, 16, 25

// find - find first element that meets criteria
let firstEven = numbers.find(x => x % 2 === 0);
let bob = people.find(person => person.name === "Bob");
console.log(firstEven); // 2
console.log(bob); // { name: "Bob", age: 30, city: "London" }

// some - check if any element meets criteria
let hasEven = numbers.some(x => x % 2 === 0);
let hasMinor = people.some(person => person.age < 18);
console.log(hasEven); // true
console.log(hasMinor); // false

// every - check if all elements meet criteria
let allPositive = numbers.every(x => x > 0);
let allAdults = people.every(person => person.age >= 18);
console.log(allPositive); // true
console.log(allAdults); // true
```

Array methods with functions provide a powerful and expressive way to work with data collections, making code more readable and maintainable than traditional loops.

### Function Best Practices

Following best practices makes your functions more readable, maintainable, and reliable. Good function design is crucial for writing maintainable code that other developers can easily understand and work with.

**Best Practices:**

- Use descriptive names that clearly indicate the function's purpose
- Keep functions small and focused on a single responsibility
- Use pure functions when possible (same input always produces same output and nothing outside the function is changed)
- Avoid side effects when possible (a *side effect* is any change outside the function: modifying a global variable or an argument object, writing to a database, printing to the console)
- Document complex logic with comments
- Use consistent parameter ordering
- Handle edge cases and errors gracefully

```javascript
// Good: Descriptive name, single responsibility
function calculateTax(amount, rate) {
    if (amount < 0) return 0;
    if (rate < 0 || rate > 1) throw new Error("Tax rate must be between 0 and 1");
    return amount * rate;
}

// Good: Pure function (no side effects)
// formatCurrency(1234.5) → "$1,234.50"
function formatCurrency(amount, currency = "USD") {
    return new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: currency
    }).format(amount);
}

// Good: Small, focused function
function isValidEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
}

// Good: Function with proper error handling
function divide(a, b) {
    if (typeof a !== 'number' || typeof b !== 'number') {
        throw new TypeError("Both arguments must be numbers");
    }
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
}

// Good: Well-documented complex function
function findLongestCommonSubsequence(str1, str2) {
    // Dynamic programming approach to find LCS
    const m = str1.length;
    const n = str2.length;
    const dp = Array(m + 1).fill().map(() => Array(n + 1).fill(0));

    // Build the DP table
    for (let i = 1; i <= m; i++) {
        for (let j = 1; j <= n; j++) {
            if (str1[i - 1] === str2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    return dp[m][n];
}
// findLongestCommonSubsequence("abcde", "ace") → 3

// Note: saveToDatabase, sendWelcomeEmail, updateAnalytics are placeholders —
// imagine they exist in your project.

// Avoid: Too many responsibilities (and it mutates the argument object)
function processUser(user) {
    // Too many things happening in one function
    user.name = user.name.trim();
    user.email = user.email.toLowerCase();
    user.age = parseInt(user.age, 10);
    saveToDatabase(user);
    sendWelcomeEmail(user);
    updateAnalytics(user);
    return user;
}

// Better: Split into smaller functions
function sanitizeUser(user) {
    return {
        ...user,
        name: user.name.trim(),
        email: user.email.toLowerCase(),
        age: parseInt(user.age, 10)
    };
}

function processUser(user) {
    const sanitizedUser = sanitizeUser(user);
    saveToDatabase(sanitizedUser);
    sendWelcomeEmail(sanitizedUser);
    updateAnalytics(sanitizedUser);
    return sanitizedUser;
}
```

Following these best practices will make your functions more reliable, testable, and maintainable, leading to better overall code quality.

### Common Beginner Mistakes

- **Forgetting `return`:** `function add(a, b) { a + b; }` returns `undefined`. Write `return a + b;`.
- **Line break after `return`:** `return` + new line + `42;` returns `undefined`. Keep the value on the same line.
- **Calling vs passing a function:** `setTimeout(sayHi(), 1000)` calls `sayHi` immediately; pass it without parentheses: `setTimeout(sayHi, 1000)`.
- **Arrow function returning an object:** `() => { name: "Bob" }` returns `undefined`; use `() => ({ name: "Bob" })`.
- **Arrow functions as object methods:** `{ name: "A", hi: () => this.name }` — `this` is not the object. Use a regular method `hi() { return this.name; }`.
- **Using `forEach` to build a result:** `const r = [1, 2].forEach(x => x * 2)` gives `undefined`; use `map`.

### Summary

Functions are essential building blocks of JavaScript programming. You've learned how to create, use, and work with functions effectively, from basic declarations to advanced concepts like higher-order functions and modern ES6+ syntax.

**Key Concepts Covered:**

- Functions encapsulate reusable code and make programs more organized
- Different syntaxes (declarations, expressions, arrow functions) serve different needs
- Parameters make functions flexible and reusable with different data
- Scope controls variable access and prevents naming conflicts
- Higher-order functions enable powerful functional programming patterns
- Array methods provide elegant ways to work with data collections

**Key Takeaways:**

- Choose the right function syntax for your specific needs
- Use parameters and default values to make functions flexible
- Understand scope to avoid bugs and write predictable code
- Leverage higher-order functions for elegant and reusable code
- Follow best practices for maintainable and reliable functions

These concepts form the foundation for more advanced JavaScript programming and modern web development. Master these fundamentals, and you'll be well-prepared to tackle complex applications and frameworks.

### Practical Exercises

#### Exercise 1: Simple Addition Function

Create a function that adds two numbers and returns the result.

- **Solution**

```javascript
// Create addition function
function add(a, b) {
    return a + b;
}

// Use the function
let result = add(5, 3);
console.log(result); // 8
```

#### Exercise 2: Greeting Function with Parameter

Write a function that takes a name as a parameter and returns a personalized greeting.

- **Solution**

```javascript
// Create greeting function
function sayHello(name) {
    return `Hello, ${name}!`;
}

// Use the function
console.log(sayHello("Alice")); // Hello, Alice!
console.log(sayHello("Bob")); // Hello, Bob!
```

#### Exercise 3: Function with Default Parameter

Create a function that multiplies two numbers, with the second number defaulting to 2.

- **Solution**

```javascript
// Function with default parameter
function multiply(a, b = 2) {
    return a * b;
}

// Use the function
console.log(multiply(5)); // 10 (5 * 2)
console.log(multiply(5, 3)); // 15 (5 * 3)
```

#### Exercise 4: Function that Returns Multiple Values

Write a function that takes a number and returns both its square and cube.

- **Solution**

```javascript
// Function returning an object
function getSquareAndCube(number) {
    return {
        square: number * number,
        cube: number * number * number
    };
}

// Use the function
let result = getSquareAndCube(4);
console.log(`Square: ${result.square}, Cube: ${result.cube}`); // Square: 16, Cube: 64
```

#### Exercise 5: Simple Calculator Function

Create a function that performs basic arithmetic operations based on a string parameter.

- **Solution**

```javascript
// Simple calculator function
function calculate(operation, a, b) {
    if (operation === "add") {
        return a + b;
    } else if (operation === "subtract") {
        return a - b;
    } else if (operation === "multiply") {
        return a * b;
    } else if (operation === "divide") {
        return a / b;
    } else {
        return "Unknown operation";
    }
}

// Use the function
console.log(calculate("add", 10, 5)); // 15
console.log(calculate("multiply", 3, 4)); // 12
console.log(calculate("power", 2, 3)); // Unknown operation
```

### Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

---

## Quiz 2: JavaScript Functions

### 1. Which of these array methods ALWAYS return a new array, whatever the callback does? *(Multiple choice)*

- [ ] `find`
- [ ] `forEach`
- [ ] `map`
- [ ] `some`
- [ ] `filter`

### 2. What happens when this code runs?

```javascript
sayHi();
const sayHi = function () { console.log("Hi"); };
```

- [ ] It prints "Hi"
- [ ] It prints undefined
- [ ] A TypeError "sayHi is not a function" is thrown
- [ ] A ReferenceError is thrown (cannot access before initialization)

### 3. What will this code print (after the timers fire)?

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```

- [ ] 2 2 2
- [ ] 0 1 2
- [ ] 3 3 3
- [ ] undefined undefined undefined

### 4. What will this code print?

```javascript
function make() {
  let c = 0;
  return () => ++c;
}
const a = make();
const b = make();
a(); a();
console.log(a(), b());
```

- [ ] 3 4
- [ ] 3 1
- [ ] 1 1
- [ ] 2 1

### 5. What will this code print?

```javascript
function greet(name = "Guest") { return name; }
console.log(greet(undefined), greet(null));
```

- [ ] null Guest
- [ ] undefined null
- [ ] Guest Guest
- [ ] Guest null

### 6. Which statements about arrow functions are true? *(Multiple choice)*

- [ ] An arrow function stored in a const can be called before that line, thanks to hoisting
- [ ] With a single-expression body (no braces) the value is returned implicitly
- [ ] They cannot use rest parameters
- [ ] They do not have their own this; it is taken from the surrounding code
- [ ] They cannot be called with new as constructors

### 7. What will this code print?

```javascript
const makeObj = () => { value: 1 };
console.log(makeObj());
```

- [ ] undefined
- [ ] A SyntaxError is thrown
- [ ] 1
- [ ] { value: 1 }