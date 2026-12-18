# Lesson 6. Developer's Vocabulary: Variable, Parameter, Keyword, Interface, API, OOP, Literal, Framework, Function, Version Control System, Protocol, IDE, Debugging, etc.

**Estimated Time:** ~23m

## Summary

Mastering developer vocabulary is essential for effective communication in the programming world and building a strong foundation in software development. This comprehensive guide covers the essential terms that every developer needs to know, from basic programming concepts to advanced development tools and methodologies. Understanding these terms not only improves your ability to communicate with other developers but also enhances your problem-solving skills and technical understanding.

## Plan

* Core Programming Terms - Variable, Parameter, Keyword, Function
* Data and Structure Terms - Literal, Interface, OOP
* Development Tools and Systems - Framework, VCS, IDE, Debugging
* Web and Communication Terms - API, Protocol
* More Words You Will Hear Every Day
* Common Beginner Mistakes
* Summary
* Practical Exercises
* Self-check Quiz

---

## Introduction

Mastering developer vocabulary is essential for effective communication in the programming world and building a strong foundation in software development. This comprehensive guide covers the essential terms that every developer needs to know, from basic programming concepts to advanced development tools and methodologies. Understanding these terms not only improves your ability to communicate with other developers but also enhances your problem-solving skills and technical understanding.

> **In simple words:** every profession has its own words: a doctor says "diagnosis", a cook says "simmer". Developers use words like *variable*, *API* or *framework* in every task, code review and interview. You don't need to memorize textbook definitions; you need to be able to explain each term in your own words and show a tiny example.

### Core Programming Terms - Variable, Parameter, Keyword, Function

#### Variable

A variable is a named storage location that holds data that can be changed during program execution. Variables are fundamental building blocks of programming that allow you to store, retrieve, and modify data throughout your program's execution.

**Key Characteristics:**

* **Named storage location** provides a way to reference data using descriptive identifiers that make code more readable and maintainable
* **Holds data that can change** allows variables to store different values at different times during program execution, making programs dynamic and flexible
* **Must be declared before use** with `let` or `const` (`var` is the old way); using a variable that was never declared throws a `ReferenceError`
* **Holds a value of some data type** (number, string, boolean, object...). In JavaScript the *value* has a type, not the variable: the same `let` variable can hold a number now and a string later ("dynamic typing"). TypeScript adds fixed types to variables
* **Can be reassigned** when declared with `let`; a `const` variable cannot be reassigned (but the object or array inside it can still be changed)

```javascript
// Variable declaration and assignment
let userName = "John";
let age = 25;
let isActive = true;

// Variable reassignment
userName = "Jane";
age = 30;

// Different data types
let numbers = [1, 2, 3];
let person = { name: "Bob", age: 28 };
```

Variables are essential for creating dynamic programs that can respond to different inputs and conditions. They enable you to store user input, calculation results, configuration settings, and any other data your program needs to work with.

#### Parameter

A parameter is a variable in a function definition that receives values when the function is called. Parameters allow functions to accept input data, making them flexible and reusable by acting as placeholders for the actual values passed when calling the function.

**Parameter vs argument:** the *parameter* is the name in the function definition (`name` in `function greet(name)`); the *argument* is the actual value you pass when calling it (`"Alice"` in `greet("Alice")`).

**Key Characteristics:**

* **Variable in function definition** serves as a placeholder that will receive actual values when the function is called
* **Receives values when called** allows functions to work with different data each time they are invoked
* **Makes functions flexible** by enabling the same function to work with different inputs without modification
* **Can have default values** that are used when no argument is provided for that parameter
* **Type can be specified** in some languages to ensure type safety and provide better error checking

```javascript
// Function with parameters
function greetUser(name, age) {
    return `Hello ${name}, you are ${age} years old`;
}

// Function with default parameters
function calculateArea(length, width = 1) {
    return length * width;
}

// Function calls with arguments
greetUser("Alice", 25);        // returns "Hello Alice, you are 25 years old"
calculateArea(5);              // returns 5 (width defaults to 1)
calculateArea(5, 3);           // returns 15
```

Parameters are crucial for creating reusable functions that can work with different data. They enable you to write flexible code that can handle various scenarios without duplicating logic.

#### Keyword

Keywords are reserved words in a programming language that have special meaning and cannot be used as identifiers. Keywords are part of the language syntax and have predefined functionality, so using them as variable names or function names will cause syntax errors.

**Key Characteristics:**

* **Reserved words with special meaning** are part of the language's core syntax and have specific functionality built into the language
* **Cannot be used as identifiers** means you cannot use keywords as variable names, function names, or other custom identifiers
* **Part of language syntax** provides the fundamental building blocks for writing programs in that language
* **Case sensitive** in most languages, including JavaScript: `if` is a keyword, `If` is not (but never name things like that)
* **Language specific** means different programming languages have different sets of keywords

```javascript
// JavaScript keywords (just a list, not runnable code)
// let, const, var          - variable declarations
// if, else, switch         - conditional statements
// for, while, do           - loops
// function, return         - functions
// class, extends, new      - object-oriented programming
// try, catch, finally      - error handling

// Valid usage
let name = "John";
if (name) {
    console.log("Name exists");
}

// Invalid usage (will cause error)
// let let = "invalid";     // SyntaxError: let is disallowed as a lexically bound name
// let if = "invalid";      // SyntaxError: Unexpected token 'if'
```

Understanding keywords is essential for writing syntactically correct code and avoiding common programming errors. They form the foundation of the language's grammar and control flow.

#### Function

A function is a reusable block of code that performs a specific task and can be called multiple times. Functions are essential for organizing code, reducing repetition, and making programs more maintainable by encapsulating logic and returning values.

**Key Characteristics:**

* **Reusable code block** allows you to write code once and use it multiple times throughout your program
* **Performs specific task** focuses on doing one thing well, following the single responsibility principle
* **Can be called multiple times** enables the same logic to be executed with different inputs or at different times
* **Can accept parameters** allows functions to work with different data by receiving input values
* **Can return values** provides a way for functions to send results back to the calling code

```javascript
// Function declaration
function addNumbers(a, b) {
    return a + b;
}

// Function expression
const multiply = function(x, y) {
    return x * y;
};

// Arrow function
const divide = (a, b) => a / b;

// Function calls
let sum = addNumbers(5, 3);        // 8
let product = multiply(4, 6);      // 24
let quotient = divide(10, 2);      // 5
```

Functions are the building blocks of modular programming and are essential for creating maintainable, testable, and reusable code.

### Data and Structure Terms - Literal, Interface, OOP

#### Literal

A literal is a value written directly in code (e.g., `42`, `"hello"`, `true`, `null`). It is the opposite of a value that is calculated or read from somewhere (user input, a file, an API). Literals are the most basic way to represent data in code.

**Key Characteristics:**

* **Values written directly in code** are hardcoded values that appear exactly as they should be used
* **The value is written as-is**: `42` always means forty-two. The *variable* that stores it can later get another value, but the literal itself is fixed
* **Different types of literals** exist for different data types, each with its own syntax
* **Basic data representation** provides the simplest way to include data in your code
* **Simple literals need no computation** (`42`, `"hello"`, `true`). Template literals with `${...}` and array/object literals with expressions inside (`[a + 1]`) are evaluated when the line runs

```javascript
// Number literals
let age = 25;           // Integer literal
let price = 19.99;      // Floating-point literal
let hex = 0xFF;         // Hexadecimal literal

// String literals
let name = "John";      // String literal
let message = 'Hello';  // String literal
let template = `Hi ${name}`; // Template literal (${name} is filled in when this line runs)

// Boolean literals
let isActive = true;    // Boolean literal
let isComplete = false; // Boolean literal

// Null literal
let selectedItem = null; // "no value on purpose"

// Array literal
let colors = ["red", "green", "blue"];

// Object literal
let person = { name: "Alice", age: 30 };
```

Literals are the foundation of data representation in programming and are used everywhere from simple variable assignments to complex data structures.

#### Interface

An interface is a contract that describes **what** something must have (properties and methods, with their names and types) without saying **how** it works inside. Code that uses an interface can work with any class or object that follows the contract. In a wider sense, "interface" means any agreed way to interact with something: a **UI** (user interface) is the buttons and screens people use, an **API** is the functions or URLs other programs use.

**Key Characteristics:**

* **Contract defining structure and behavior** specifies what methods and properties a class must have
* **Implemented by classes or objects**: a class that `implements` an interface must provide all the required members, otherwise the compiler reports an error
* **Ensures consistency** across different implementations by enforcing a common structure
* **Promotes maintainability** by making it easier to modify and extend code while maintaining compatibility
* **Language specific concept**: JavaScript has no `interface` keyword; TypeScript (you will learn it in the practical part), Java and C# do

```typescript
// TypeScript: a real interface (describes WHAT, not HOW)
interface Shape {
    getArea(): number;
    getPerimeter(): number;
}

class Rectangle implements Shape {
    width: number;
    height: number;

    constructor(width: number, height: number) {
        this.width = width;
        this.height = height;
    }

    getArea(): number {
        return this.width * this.height;
    }

    getPerimeter(): number {
        return 2 * (this.width + this.height);
    }
}

const shape: Shape = new Rectangle(2, 3);
console.log(shape.getArea(), shape.getPerimeter()); // 6 10
// If Rectangle forgot getPerimeter(), TypeScript would report:
// Class 'Rectangle' incorrectly implements interface 'Shape'.
```

Plain JavaScript can only imitate this, for example with an "abstract" base class that throws if a method is not overridden. Note that this check happens only at runtime, when the method is called:

```javascript
// Interface-like imitation in plain JavaScript (abstract base class)
class Shape {
    constructor() {
        if (this.constructor === Shape) {
            throw new Error("Cannot instantiate abstract class");
        }
    }

    // Methods that must be implemented
    getArea() {
        throw new Error("Method must be implemented");
    }

    getPerimeter() {
        throw new Error("Method must be implemented");
    }
}

// Class implementing the interface
class Rectangle extends Shape {
    constructor(width, height) {
        super();
        this.width = width;
        this.height = height;
    }

    getArea() {
        return this.width * this.height;
    }

    getPerimeter() {
        return 2 * (this.width + this.height);
    }
}
```

Interfaces are crucial for creating flexible, maintainable code that can be easily extended and modified. They provide a blueprint for how classes should behave.

#### Object-Oriented Programming (OOP)

OOP is a programming paradigm based on objects containing data and methods. OOP organizes code into objects that represent real-world entities, promoting code reusability, maintainability, and making complex systems easier to manage.

**Key Characteristics:**

* **Programming paradigm based on objects** structures code around objects that contain both data and behavior
* **Objects contain data and methods** combine state (properties) and behavior (methods) in a single unit
* **Promotes code reusability and safety** through the four principles below
* **Makes complex systems manageable** by breaking them down into smaller, related objects
* **Real-world modeling** allows you to represent real-world concepts and relationships in code

**The four OOP principles** (a very common interview question):

* **Encapsulation**: keep data and the methods that work with it together, and hide internal details (e.g. a private `#balance` field that can be changed only through `deposit()`)
* **Abstraction**: expose only what is needed to use an object (`car.start()`) and hide the complex details of how it works
* **Inheritance**: a class can reuse and extend another class (`class ElectricCar extends Car`)
* **Polymorphism**: different classes can be used through the same method name, each with its own behavior (`shape.getArea()` works for both a `Circle` and a `Rectangle`)

```javascript
// OOP example
class Car {
    constructor(brand, model, year) {
        this.brand = brand;      // Data (properties)
        this.model = model;
        this.year = year;
        this.speed = 0;
    }

    // Methods (behaviors)
    start() {
        console.log(`${this.brand} ${this.model} started`);
    }

    accelerate(speedIncrease) {
        this.speed += speedIncrease;
        console.log(`Speed increased to ${this.speed} mph`);
    }

    getInfo() {
        return `${this.year} ${this.brand} ${this.model}`;
    }
}

// Creating objects
let myCar = new Car("Toyota", "Camry", 2023);
myCar.start();                // Toyota Camry started
myCar.accelerate(30);         // Speed increased to 30 mph
console.log(myCar.getInfo()); // 2023 Toyota Camry
```

OOP is essential for building large, complex applications that need to be maintainable and extensible. It provides a natural way to model real-world problems in code.

### Development Tools and Systems - Framework, VCS, IDE, Debugging

#### Framework

A framework is a collection of pre-written code that provides structure and common functionality for applications. Frameworks speed up development by providing ready-made solutions for common problems, enforcing best practices and reducing the amount of code you need to write.

**Key Characteristics:**

* **Collection of pre-written code** provides a foundation of tested, reliable code that you can build upon
* **Provides structure and functionality** offers a standardized way to organize and structure your application
* **Speeds up development** by eliminating the need to write common functionality from scratch
* **Enforces best practices** by providing patterns and conventions that have been proven to work well
* **Reduces code duplication** by providing reusable components and utilities

**Framework vs library.** With a **library** *you* are in charge: you call its functions when you need them (e.g. React, Lodash, date-fns). A **framework** is in charge: it defines the structure of the application and calls *your* code at the right moments (e.g. NestJS, Angular, Express as a minimal web framework). This is often called "inversion of control": "you call a library, a framework calls you".

```javascript
// Express.js framework example (install first: npm install express)
const express = require('express');
const app = express();

// Framework provides structure
app.get('/', (req, res) => {
    res.send('Hello World!');
});

app.post('/users', (req, res) => {
    // Handle user creation
    res.json({ message: 'User created' });
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});

// React example - React is a LIBRARY for building user interfaces, not a framework
// (this is JSX syntax, it needs a build tool such as Vite to run)
function App() {
    return <h1>Hello World!</h1>;
}
```

Frameworks are essential for modern development as they provide proven solutions to common problems and help maintain consistency across projects.

#### Version Control System (VCS)

A VCS is a system that tracks changes to files over time, allowing multiple versions and collaboration. VCS is essential for managing code changes, collaborating with teams, and maintaining project history, providing a safety net for your code.

**Key Characteristics:**

* **Tracks changes to files over time** maintains a complete history of all modifications made to your code
* **Allows multiple versions** enables you to create branches and work on different features simultaneously
* **Enables collaboration** allows multiple developers to work on the same project at the same time and helps combine (merge) their changes; when two people change the same lines, the VCS shows a *conflict* to resolve
* **Provides project history** gives you a complete record of what changes were made and when
* **Safety net for code** allows you to revert to previous versions if something goes wrong

```bash
# Git commands (most popular VCS)
git init                    # Initialize repository
git add filename.js         # Stage changes (prepare them for the next commit)
git commit -m "Add feature" # Save a snapshot of the staged changes
git push origin main        # Upload commits to the remote (e.g. GitHub)
git pull origin main        # Download remote changes and merge them in
git log                     # View history
git branch feature-branch   # Create branch
git merge feature-branch    # Merge feature-branch into the current branch
```

Note: **Git** is the VCS program on your computer; **GitHub** (like GitLab or Bitbucket) is a website that stores Git repositories online. VCS is crucial for professional development and is used in virtually every software project to manage code changes and enable team collaboration.

#### Integrated Development Environment (IDE)

An IDE is software that combines code editing, debugging, and build tools in one interface. IDEs provide a comprehensive development environment with features like syntax highlighting, code completion, debugging tools, and project management. Popular choices for JavaScript: **VS Code** (strictly speaking a code editor, but with extensions it works like an IDE) and **WebStorm** (a full IDE).

**Key Characteristics:**

* **Combines multiple tools in one interface** provides all the tools you need for development in a single application
* **Code editing and debugging** offers advanced text editing capabilities with integrated debugging features
* **Build and deployment tools** includes tools for compiling, building, and deploying your applications
* **Project management** helps organize and manage complex projects with multiple files and dependencies
* **Productivity features** includes code completion, syntax highlighting, refactoring tools, and more

```javascript
// IDE features demonstrated
// 1. Syntax highlighting
function calculateTotal(price, tax) {
    return price * (1 + tax);
}

// 2. Code completion
let user = {
    name: "John",
    age: 30
};
// user.   <- when you type the dot, the IDE suggests: name, age

// 3. Error detection
let x = 5;
x.toUpperCase(); // In TypeScript (or JS with // @ts-check) the IDE underlines it:
                 // Property 'toUpperCase' does not exist on type 'number'.
                 // In plain JS you only find out when the code runs: TypeError

// 4. Debugging
debugger; // Pauses here when DevTools / a debugger is attached (otherwise ignored)
console.log("Debug point reached");
```

IDEs significantly improve developer productivity by providing integrated tools and features that make coding more efficient and less error-prone.

#### Debugging

Debugging is the process of finding and fixing errors (bugs) in code. Debugging is a crucial skill for developers that involves identifying problems, understanding their causes, and implementing solutions.

**Key Characteristics:**

* **Process of finding and fixing errors** involves systematically identifying and resolving issues in your code
* **Identifying problem causes** requires understanding why the error occurred and what conditions led to it
* **Implementing solutions** involves making the necessary changes to fix the problem and prevent it from recurring
* **Essential developer skill** that every programmer must master to create reliable software
* **Systematic approach** uses structured methods to efficiently locate and resolve issues

```javascript
// Debugging example
function findLargestNumber(numbers) {
    // 1. Add console.log statements to see what is happening
    console.log("Input array:", numbers);

    let largest = numbers[0];

    for (let i = 1; i < numbers.length; i++) {
        if (numbers[i] > largest) {
            largest = numbers[i];
        }
        console.log(`i = ${i}, current largest = ${largest}`);
    }

    // 2. Use the debugger statement: execution pauses here only when
    //    DevTools or a debugger is attached; otherwise it is ignored
    debugger;

    return largest;
}

let result = findLargestNumber([3, 7, 2, 9, 1]);
console.log("Result:", result); // Result: 9

// 3. Check edge cases
console.log(findLargestNumber([]));       // undefined - is that what we want?
console.log(findLargestNumber([-5, -2])); // -2
```

To pause on any line without editing the code, set a **breakpoint**: click left of the line number in VS Code or browser DevTools, then run the code in debug mode (in VS Code: *Run and Debug*; in a terminal: `node inspect app.js`). While paused you can inspect variables and run the code step by step.

Debugging skills are essential for creating reliable software and are developed through practice and experience with different types of problems.

### Web and Communication Terms - API, Protocol

#### API (Application Programming Interface)

An API is a set of rules and protocols that allows different software applications to communicate. APIs enable different systems to work together by defining how they should interact, making them essential for modern web development and system integration.

Think of a waiter in a restaurant: you don't go into the kitchen, you give your order to the waiter in an agreed format and get your dish back. In web development "API" usually means a **web API**: a set of URLs (*endpoints*) on a server that you send HTTP requests to and get data back, usually as JSON. But any library or platform has an API too: array methods like `map()`, Node.js's `fs` module and the browser's `fetch()` are all APIs.

**Key Characteristics:**

* **Set of rules and protocols** defines how different systems should communicate and exchange data
* **Enables application communication** allows different software systems to work together seamlessly
* **Defines interaction methods** specifies the format and structure of requests and responses
* **Essential for web development** provides the foundation for building modern web applications
* **System integration** enables different services and applications to work together

```javascript
// API usage example
async function fetchUserData(userId) {
    try {
        // API call to external service
        const response = await fetch(`https://api.example.com/users/${userId}`);

        if (!response.ok) {
            throw new Error('Failed to fetch user data');
        }

        const userData = await response.json();
        return userData;
    } catch (error) {
        console.error('API Error:', error);
        throw error;
    }
}

// Using the API
fetchUserData(123)
    .then(user => console.log('User:', user))
    .catch(error => console.error('Error:', error));
```

APIs are fundamental to modern software development and enable the creation of complex, interconnected systems.

#### Protocol

A protocol is a set of rules that define how data is transmitted and received over a network. Protocols ensure that different systems can communicate effectively by following standardized rules, making them fundamental to internet communication. Examples: **HTTP/HTTPS** (web pages and APIs), **TCP/IP** (delivering data across the internet), **WebSocket** (two-way real-time connection), **SSH** (secure remote access, also used by Git), **SMTP** (sending email).

**Key Characteristics:**

* **Set of rules for data transmission** defines the format and structure of data being exchanged
* **Defines communication standards** ensures that all systems follow the same rules for communication
* **Ensures system compatibility** allows different systems to work together regardless of their underlying technology
* **Network communication** provides the foundation for all internet-based communication
* **Internet foundation** forms the basis of how the internet and web technologies work

```javascript
// HTTP protocol example
// Request format
GET /api/users HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer token123

// Response format
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 93

{
    "users": [
        {"id": 1, "name": "John"},
        {"id": 2, "name": "Jane"}
    ]
}

// WebSocket protocol example (works in browsers and in Node.js 22+)
const socket = new WebSocket('ws://localhost:8080');
socket.onopen = function(event) {
    console.log('WebSocket connection opened');
};
```

Protocols are essential for enabling communication between different systems and are the foundation of modern internet technologies.

### More Words You Will Hear Every Day

| Term | Meaning in simple words |
| :--- | :--- |
| **Argument** | The actual value passed to a function when calling it |
| **Library** | Ready-made code you call when you need it (e.g. Lodash) |
| **Runtime** | The environment that runs your code: the browser or Node.js |
| **Package / dependency** | A library installed with npm and listed in `package.json` |
| **Repository (repo)** | A project folder tracked by Git, often also stored on GitHub |
| **Terminal / CLI** | A text window where you type commands (`node app.js`, `git status`) |
| **Bug** | An error in code that makes the program behave incorrectly |
| **Refactoring** | Improving the structure of code without changing what it does |
| **Deploy** | Putting your application on a server so that users can access it |

### Common Beginner Mistakes

* **Mixing up parameter and argument:** the parameter is the name in the definition, the argument is the value in the call.
* **Calling every tool a framework:** React and Lodash are libraries; NestJS and Angular are frameworks.
* **Thinking Git and GitHub are the same:** Git is the version control program; GitHub is a website that hosts Git repositories.
* **Thinking an API is only a web URL:** any documented way for code to use other code is an API (`Array.prototype.map`, Node.js `fs`).
* **Thinking `const` makes a value unchangeable:** `const` only forbids reassignment; `const list = []; list.push(1);` works.
* **Memorizing definitions without examples:** in an interview, a short explanation in your own words plus a tiny example is worth more than a textbook phrase.

### Summary

Essential developer vocabulary is the foundation of effective communication in the development world: with it you can understand tasks, documentation, code reviews and interview questions, and explain your own solutions clearly.

**Key Concepts:**

* **Core programming terms form the foundation** of all software development and provide the basic building blocks for writing code
* **Data structures enable complex applications** by providing ways to organize and manipulate data efficiently
* **Development tools improve productivity** by providing integrated environments and automated processes
* **Web terms are essential for modern development** as most applications today are web-based or web-connected

**Key Takeaways:**

* **Master core programming concepts** to build a solid foundation for all future learning
* **Understand data structures and OOP** to create maintainable, scalable applications
* **Learn to use development tools effectively** to improve productivity and code quality
* **Familiarize yourself with web technologies** to stay current with modern development practices
* **Practice using these terms in context** to reinforce understanding and improve communication skills

---

### Practical Exercises

#### Exercise 1: Simple Vocabulary Quiz

Create a simple quiz that tests basic programming terms.

**Task:**

Build a JavaScript function that displays programming questions and answers. The function should:

* Show each question with its answer
* Count the total number of questions
* Display the final score (in this simple version every question shown counts as 1 point)

**Input Example:**

```javascript
startQuiz();
```

**Expected Output:**

```plaintext
Question 1: What is a variable?
Answer: A named storage location for data

Question 2: What does API stand for?
Answer: Application Programming Interface

Question 3: What is debugging?
Answer: Finding and fixing errors in code

Quiz completed! Score: 3/3
```

* **Solution**

```javascript
// Simple vocabulary quiz
function startQuiz() {
    const questions = [
        {
            question: "What is a variable?",
            answer: "A named storage location for data"
        },
        {
            question: "What does API stand for?",
            answer: "Application Programming Interface"
        },
        {
            question: "What is debugging?",
            answer: "Finding and fixing errors in code"
        }
    ];

    let score = 0;

    questions.forEach((q, index) => {
        console.log(`Question ${index + 1}: ${q.question}`);
        console.log(`Answer: ${q.answer}`);
        console.log(""); // empty line between questions
        score++;
    });

    console.log(`Quiz completed! Score: ${score}/${questions.length}`);
}

startQuiz();
```

#### Exercise 2: Programming Terms Dictionary

Create a simple dictionary of programming terms.

**Task:**

Build a JavaScript object that stores programming terms and their definitions. Create a function that looks up terms and displays their meanings.

**Input Example:**

```javascript
lookUpTerm("variable");
lookUpTerm("function");
lookUpTerm("unknown");
```

**Expected Output:**

```plaintext
variable: A named storage location that holds data
function: A block of code that performs a specific task
Term "unknown" not found in dictionary
```

* **Solution**

```javascript
// Programming terms dictionary
const programmingTerms = {
    "variable": "A named storage location that holds data",
    "function": "A block of code that performs a specific task",
    "loop": "A way to repeat code multiple times",
    "array": "A collection of items stored in a single variable",
    "object": "A collection of properties and methods"
};

// Function to look up a term
function lookUpTerm(term) {
    const definition = programmingTerms[term.toLowerCase()];
    if (definition) {
        console.log(`${term}: ${definition}`);
    } else {
        console.log(`Term "${term}" not found in dictionary`);
    }
}

// Test the dictionary
lookUpTerm("variable");
lookUpTerm("function");
lookUpTerm("unknown");
```

#### Exercise 3: Simple Code Comment Generator

Create a function that generates basic comments for code.

**Task:**

Build two JavaScript functions:

* `generateComment()` - creates a comment from a description
* `addComment()` - adds a comment above a line of code

**Input Example:**

```javascript
const code = "let name = 'John';";
const commentedCode = addComment(code, "Create a variable to store name");
console.log(commentedCode);
```

**Expected Output:**

```plaintext
// Create a variable to store name
let name = 'John';
```

* **Solution**

```javascript
// Function to generate code comments
function generateComment(description) {
    return `// ${description}`;
}

// Function to add comments to code
function addComment(code, comment) {
    return `${generateComment(comment)}\n${code}`;
}

// Test the comment generator
const code = "let name = 'John';";
const commentedCode = addComment(code, "Create a variable to store name");
console.log(commentedCode);
```

#### Exercise 4: Simple Error Message Translator

Create a function that translates common error messages into plain English.

**Task:**

Build a JavaScript function that takes error messages and translates them into simple explanations that beginners can understand.

**Input Example:**

```javascript
translateError("ReferenceError");
translateError("undefined is not a function");
translateError("UnknownError");
```

**Expected Output:**

```plaintext
Error: ReferenceError
Translation: You're trying to use a variable that doesn't exist

Error: undefined is not a function
Translation: You're trying to call something that isn't a function

Unknown error: UnknownError
```

* **Solution**

```javascript
// Error message translator
const errorTranslations = {
    "ReferenceError": "You're trying to use a variable that doesn't exist",
    "TypeError": "You're trying to use a value in the wrong way",
    "SyntaxError": "There's a mistake in your code syntax",
    "undefined is not a function": "You're trying to call something that isn't a function"
};

function translateError(errorMessage) {
    const translation = errorTranslations[errorMessage];
    if (translation) {
        console.log(`Error: ${errorMessage}`);
        console.log(`Translation: ${translation}`);
        console.log(""); // empty line between results
    } else {
        console.log(`Unknown error: ${errorMessage}`);
    }
}

// Test the translator
translateError("ReferenceError");
translateError("undefined is not a function");
translateError("UnknownError");
```

#### Exercise 5: Simple Development Tool Simulator

Create a basic simulator for common development commands.

**Task:**

Build a JavaScript class that simulates basic development operations:

* Create files in a project
* List all files in the project
* Run common development commands

**Input Example:**

```javascript
const devTools = new SimpleDevTools();
devTools.createFile("index.js");
devTools.createFile("style.css");
devTools.listFiles();
devTools.runCommand("npm start");
```

**Expected Output:**

```plaintext
Created file: index.js
Created file: style.css
Files in project:
- index.js
- style.css
Running: npm start
Starting the application...
```

* **Solution**

```javascript
// Simple development tool simulator
class SimpleDevTools {
    constructor() {
        this.files = [];
    }

    // Simulate creating a file
    createFile(filename) {
        this.files.push(filename);
        console.log(`Created file: ${filename}`);
    }

    // Simulate listing files
    listFiles() {
        console.log("Files in project:");
        this.files.forEach(file => console.log(`- ${file}`));
    }

    // Simulate running a command
    runCommand(command) {
        console.log(`Running: ${command}`);
        if (command === "npm start") {
            console.log("Starting the application...");
        } else if (command === "git status") {
            console.log("On branch main, nothing to commit");
        } else {
            console.log("Command executed successfully");
        }
    }
}

// Test the simulator
const devTools = new SimpleDevTools();
devTools.createFile("index.js");
devTools.createFile("style.css");
devTools.listFiles();
devTools.runCommand("npm start");
```

### Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

---

## Quiz 6: Developer's Vocabulary

**Estimated Time:** ~7m

### 1. Which of the following are network protocols?

- [ ] HTTPS
- [ ] JSON
- [ ] VS Code
- [ ] SMTP
- [ ] Node.js

### 2. A function returns a wrong result and you want execution to stop at a specific line so you can inspect variables, without editing the source code. What should you do?

- ( ) Run git log to see where the bug is
- ( ) Rename the variables so the IDE highlights them
- ( ) Set a breakpoint on that line and run the code in debug mode
- ( ) Add the keyword pause to that line

### 3. In TypeScript, class Rectangle implements Shape, but Rectangle forgets one method that the Shape interface requires. What happens?

- ( ) Nothing until the missing method is called at runtime
- ( ) The missing method is generated automatically and returns undefined
- ( ) Plain JavaScript and TypeScript both ignore interfaces, so no error ever appears
- ( ) The TypeScript compiler reports that the class incorrectly implements the interface

### 4. A BankAccount class stores its balance in a private #balance field that can only be changed through deposit() and withdraw(). Which OOP principle does this mainly illustrate?

- ( ) Encapsulation
- ( ) Polymorphism
- ( ) Inheritance
- ( ) Inversion of control

### 5. Consider:
```javascript
function sendEmail(to, subject) { /* ... */ }
sendEmail("bob@mail.com", "Hello");
```
### Which description is correct?

- ( ) sendEmail and to are keywords; the strings are variables
- ( ) to and subject are parameters; "bob@mail.com" and "Hello" are arguments
- ( ) to and subject are arguments; the two strings are parameters
- ( ) All four are parameters

### 6. Which statement correctly contrasts a library and a framework?

- ( ) You call a library's functions when you need them, while a framework defines the app structure and calls your code
- ( ) A framework is always smaller than a library
- ( ) There is no difference; both words mean the same thing
- ( ) A library defines the application structure and calls your code, while you call a framework's functions

### 7. In the line `const total = price * 2 + 10; const label = "Total";` which items are literals?

- [ ] 10
- [ ] price
- [ ] total
- [ ] 2
- [ ] "Total"