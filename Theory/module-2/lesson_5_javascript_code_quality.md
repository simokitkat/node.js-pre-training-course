# Lesson 5. JavaScript Code Quality: Code Style, Error Handling, Comments, JSON

## Lesson Overview

### Summary

Writing quality JavaScript code is essential for building maintainable, readable, and robust applications. This article covers the fundamental practices that make your code professional-grade: consistent styling, proper error handling, effective commenting, and JSON data exchange. These skills are crucial for team collaboration and long-term project success.

### Plan

- Introduction
- What is Code Style?
- Naming Conventions
- Indentation and Spacing
- Linting Tools
- Types of Errors
- Try/Catch/Finally
- Custom Errors
- Single-Line Comments
- Multi-Line Comments
- Comment Best Practices
- What is JSON?
- JSON Syntax Rules
- JSON.parse()
- JSON.stringify()
- JSON in API Communication
- Common Beginner Mistakes
- Summary
- Practical Exercises
- Self-check Quiz

---

## Introduction

Writing quality JavaScript code is essential for building maintainable, readable, and robust applications. This article covers the fundamental practices that make your code professional-grade: consistent styling, proper error handling, effective commenting, and JSON data exchange. These skills are crucial for team collaboration and long-term project success.

> **Info — In simple words:** code is a recipe that other cooks (and future you) will read. **Code style** is neat handwriting with the same layout on every page, **error handling** is plan B for when the oven breaks, **comments** are notes in the margin explaining *why* you did something, and **JSON** is a standard order form that every kitchen (program, in any language) can read.

## What is Code Style?

Code style refers to consistent formatting and naming conventions that make code readable and maintainable. It encompasses everything from how you name variables and functions to how you structure your code layout and organize your files. Consistent style is crucial for team collaboration and reduces cognitive load when reading and debugging code.

When multiple developers work on the same project, having a unified code style becomes essential. Without it, code can become a chaotic mix of different approaches, making it difficult to understand, maintain, and debug. A well-defined code style acts as a common language that all team members can understand and follow.

**Key Benefits:**

- **Consistent formatting and naming** makes code predictable and easier to scan, allowing developers to quickly understand the codebase structure
- **Improves readability and maintainability** by making code self-documenting and easier to modify, reducing the time needed for future updates
- **Essential for team collaboration** as everyone follows the same standards, reducing confusion and enabling seamless code handoffs
- **Reduces cognitive load** by requiring less mental effort to understand code structure, making development more efficient
- **Makes debugging easier** as consistent patterns help quickly identify issues and anomalies in the codebase

Good code style is like good writing - it follows conventions that make the content accessible to others. Just as a well-formatted document is easier to read than a poorly formatted one, well-styled code is easier to understand, maintain, and extend. It's not just about aesthetics; it's about creating a foundation for long-term project success.

## Naming Conventions

Follow consistent naming patterns for different types of identifiers (names you give to variables, functions, classes, etc.) to make code self-documenting and reduce the need for excessive comments. Good naming conventions are one of the most powerful tools for writing maintainable code, as they make the code's intent clear without requiring additional documentation.

The choice of names in your code directly impacts how quickly other developers (including your future self) can understand what the code does. A well-named variable or function can eliminate the need for comments, while a poorly named one can make even simple code confusing. Names should clearly express the purpose and context of the identifier.

**Naming Standards:**

- **camelCase for variables and functions** like `userName` and `calculateTotal()` is used for most identifiers in JavaScript, providing a consistent pattern for regular code elements
- **PascalCase for constructors and classes** such as `UserAccount` and `DatePicker` distinguishes constructors from regular functions, making the code's intent immediately clear
- **UPPER_SNAKE_CASE for constants** like `MAX_RETRY_ATTEMPTS` and `API_BASE_URL` makes fixed, hard-coded configuration values easily identifiable (ordinary `const` variables, e.g. `const user = getUser()`, still use camelCase)
- **Use descriptive names** such as `isLoggedIn` instead of `flag` ensures that names explain what they represent without requiring additional context
- **Avoid abbreviations** by writing `calculateUserAge()` instead of `calcUsrAge()` because clarity is more important than brevity in professional code

```javascript
// Variables and functions
let userName = "John";
let isUserLoggedIn = true;
function calculateTotalPrice() { }
function validateEmailAddress() { }

// Constructors and classes
class UserAccount { }
class ShoppingCart { }
function UserProfile() { }

// Constants
const MAX_RETRY_ATTEMPTS = 3;
const API_BASE_URL = "https://api.example.com";
const DEFAULT_TIMEOUT = 5000;

// Good descriptive names
let userAccountBalance = 1000;
let hasValidEmail = true;
let numberOfRetryAttempts = 0;
```

## Indentation and Spacing

Proper indentation and spacing improve code readability by making structure visually clear and reducing visual clutter. These formatting elements help developers quickly understand the code's hierarchy and logical flow, making it easier to scan and comprehend.

Indentation serves as a visual representation of the code's structure, showing the relationship between different blocks of code. Consistent spacing around operators and keywords makes the code less dense and more approachable. When done correctly, formatting can make complex logic appear simple and organized.

**Formatting Guidelines:**

- **Use 2 or 4 spaces for indentation** consistently throughout the project to create a clear visual hierarchy that shows code structure at a glance
- **Consistent spacing around operators** by writing `a + b` instead of `a+b` makes operators more readable and reduces visual clutter
- **Blank lines to separate logical sections** group related code together for better organization and easier navigation through the codebase
- **Line length limits** of 80-120 characters improve readability by preventing horizontal scrolling and making code easier to review
- **Align related code elements** for better visual structure and easier comparison, especially when working with similar data structures

```javascript
// Good formatting
function processUserData(user) {
    if (user && user.isActive) {
        const processedData = {
            id: user.id,
            name: user.name.trim(),
            email: user.email.toLowerCase(),
            lastLogin: new Date()
        };

        // Log processing completion
        console.log(`Processed user: ${processedData.name}`);

        return processedData;
    }

    return null;
}

// Spacing around operators
let totalPrice = basePrice + tax + shipping;
let discount = totalPrice * DISCOUNT_RATE;
let isEligible = age >= 18 && hasValidLicense;

// Logical grouping with blank lines
function validateForm(formData) {
    const errors = [];

    // Validate required fields
    if (!formData.name) {
        errors.push("Name is required");
    }

    if (!formData.email) {
        errors.push("Email is required");
    }

    // Validate email format
    if (formData.email && !isValidEmail(formData.email)) {
        errors.push("Invalid email format");
    }

    return errors;
}
```

## Linting Tools

A **linter** is a program that reads your code (without running it) and reports suspicious or rule-breaking places. ESLint, the standard linter for JavaScript and TypeScript, and other linting tools help maintain consistent code style automatically by analyzing code for style violations and potential errors. These tools act as automated code reviewers, catching issues before they become problems and ensuring that all team members follow the same standards.

Linting tools work by parsing your code and checking it against a set of predefined rules. They can catch everything from syntax errors to style violations, helping maintain code quality across large projects. Modern IDEs integrate with these tools to provide real-time feedback, making it easier to write clean code from the start.

**Linting Benefits:**

- **Automated style checking** catches violations automatically without manual review, ensuring consistent code quality across the entire project
- **Configurable rules** allow customization for your team's specific needs and preferences, adapting the tool to your coding standards
- **IDE integration** provides real-time feedback while coding to help prevent issues early in the development process
- **Pre-commit hooks** (scripts that run automatically before every `git commit`, usually set up with tools like Husky and lint-staged) prevent bad code from being committed to version control, maintaining code quality at the repository level
- **Team consistency** ensures everyone follows the same rules, reducing code review overhead and enabling faster development cycles

Since ESLint 9 the configuration lives in a single **`eslint.config.js`** file ("flat config") in the project root. The old `.eslintrc.json` / `.eslintrc.js` files are deprecated, and **ESLint 10 no longer reads them at all**, so old tutorials that show `.eslintrc` are outdated. The quickest start is `npm init @eslint/config@latest`, which asks a few questions and creates the file for you.

```javascript
// eslint.config.js (ESLint 9+ "flat config")
// Install first: npm install --save-dev eslint @eslint/js globals
const js = require("@eslint/js");
const globals = require("globals");

module.exports = [
    js.configs.recommended, // ESLint's recommended set of rules
    {
        files: ["**/*.js"],
        languageOptions: {
            ecmaVersion: "latest",
            sourceType: "commonjs",
            globals: globals.node // allow Node.js globals such as `process`
        },
        rules: {
            "no-unused-vars": "error", // declared but never used
            "prefer-const": "error",   // use const if a variable is never reassigned
            "eqeqeq": "error",         // require === and !== instead of == and !=
            "no-console": "warn"       // warn about leftover console.log calls
        }
    }
];
```

```javascript
// bad.js - code that breaks these rules
let price = 100;
var unused = 5;
if (price == "100") console.log("equal");

// Running `npx eslint bad.js` prints:
//   1:5   error    'price' is never reassigned. Use 'const' instead  prefer-const
//   2:5   error    'unused' is assigned a value but never used       no-unused-vars
//   3:11  error    Expected '===' and instead saw '=='               eqeqeq
//   3:21  warning  Unexpected console statement                      no-console
```

**ESLint vs Prettier.** ESLint looks for *code-quality* problems (unused variables, `==`, unreachable code). **Prettier** is a *code formatter*: it rewrites spacing, quotes, semicolons and line breaks automatically, so the team never argues about formatting. ESLint's own formatting rules (`indent`, `quotes`, `semi`) are deprecated; leave formatting to Prettier (`npm install --save-dev prettier`, then `npx prettier --write .`). Most editors can run both every time you save a file.

```javascript
// Before Prettier
const user={name:"John",age:30}
function greet(u){return "Hi "+u.name}

// After `npx prettier --write file.js`
const user = { name: "John", age: 30 };
function greet(u) {
  return "Hi " + u.name;
}
```

```javascript
// Code that passes the ESLint config above
function calculateDiscount(price, userTier) {
    const DISCOUNT_RATES = {
        premium: 0.2,
        standard: 0.1,
        basic: 0.05
    };

    const rate = DISCOUNT_RATES[userTier] || 0;
    return price * (1 - rate);
}

module.exports = { calculateDiscount }; // exported, so it is "used"
```

## Types of Errors

JavaScript has different types of errors that can occur during execution, each requiring different handling approaches. Understanding these error types is crucial for effective debugging and error handling, as each type provides specific information about what went wrong and where.

Errors in JavaScript are objects that contain information about what went wrong: a `name` (for example `"TypeError"`), a `message` describing the error, and a `stack` (the **stack trace**: the list of function calls and line numbers that led to the error). By understanding the different error types, you can write more robust error handling code and provide better user experiences when things go wrong.

**Common Error Types:**

- **SyntaxError** occurs with invalid syntax like missing brackets or quotes. If your own file has a syntax error, the engine refuses to run the file at all, so `try/catch` in that same file cannot catch it. At runtime you mostly meet SyntaxError from `JSON.parse()` with invalid JSON
- **ReferenceError** happens when trying to use a variable or function that was never declared in the current scope (or a `let`/`const` variable before its declaration line)
- **TypeError** occurs when operations are performed on wrong data types, such as calling methods that don't exist on certain values
- **RangeError** happens with invalid array lengths or number ranges when values exceed the allowed limits for certain operations
- **Custom errors** are user-defined errors for specific scenarios that allow for more precise error handling and better debugging information

```javascript
// SyntaxError - missing closing quote: the whole file would not run
// let name = "John;
// SyntaxError at runtime - invalid JSON
try {
    JSON.parse("{ bad json }");
} catch (error) {
    console.log("Caught SyntaxError:", error.message);
    // Caught SyntaxError: Expected property name or '}' in JSON at position 2 (line 1 column 3)
}

// ReferenceError - undefined variable
try {
    console.log(undefinedVariable); // ReferenceError: undefinedVariable is not defined
} catch (error) {
    console.log("Caught ReferenceError:", error.message);
}

// TypeError - wrong method on data type
try {
    let num = 42;
    num.toUpperCase(); // TypeError: num.toUpperCase is not a function
} catch (error) {
    console.log("Caught TypeError:", error.message);
}

// RangeError - invalid array length
try {
    new Array(-1); // RangeError: Invalid array length
} catch (error) {
    console.log("Caught RangeError:", error.message);
}

// Custom error (see "Custom Errors" below)
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = "ValidationError";
        this.field = field;
    }
}

try {
    throw new ValidationError("Email is required", "email");
} catch (error) {
    console.log(error.name, error.field, error.message); // ValidationError email Email is required
}
```

## Try/Catch/Finally

Use try/catch/finally blocks to handle errors gracefully and prevent application crashes while providing meaningful feedback to users. This error handling mechanism allows you to anticipate potential problems and provide alternative paths when things go wrong, making your applications more robust and user-friendly.

The try/catch/finally structure provides a clean way to separate normal code execution from error handling logic. The try block contains code that might throw an error, the catch block handles any errors that occur, and the finally block ensures cleanup code always runs regardless of success or failure.

**Error Handling Structure:**

- **try** block contains code that might throw an error, protecting risky operations that could cause application failures
- **catch** block handles and processes errors by providing fallback behavior or meaningful user feedback when things go wrong
- **finally** block always executes cleanup code to ensure resources are properly released regardless of success or failure (it runs even if `try` or `catch` contains `return`)
- **Prevent application crashes** through graceful error recovery that keeps the application running even when unexpected issues occur
- **Provide user feedback** with meaningful error messages that help users understand what happened and how to proceed

```javascript
function divideNumbers(a, b) {
    try {
        if (typeof a !== 'number' || typeof b !== 'number') {
            throw new TypeError("Both arguments must be numbers");
        }

        if (b === 0) {
            throw new Error("Division by zero is not allowed");
        }

        return a / b;
    } catch (error) {
        console.error("Error occurred:", error.message);

        // Return appropriate fallback value
        return null;
    } finally {
        console.log("Division operation completed");
    }
}

// Usage with error handling
let result = divideNumbers(10, 0);
if (result === null) {
    console.log("Division failed, using default value");
    result = 0;
}
// Output:
// Error occurred: Division by zero is not allowed
// Division operation completed
// Division failed, using default value

// More complex error handling (browser code: in Node.js, fetch() needs a full URL like "https://...")
async function fetchUserData(userId) {
    let userData = null;

    try {
        const response = await fetch(`/api/users/${userId}`);

        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }

        userData = await response.json();
        console.log("User data fetched successfully");

    } catch (error) {
        console.error("Failed to fetch user data:", error.message);

        // Provide user-friendly error message
        if (error.message.includes('404')) {
            console.log("User not found");
        } else if (error.message.includes('500')) {
            console.log("Server error, please try again later");
        } else {
            console.log("Network error, please check your connection");
        }
    } finally {
        // Cleanup operations
        console.log("API call completed");
    }

    return userData;
}
```

> **Warning:** Do not "swallow" errors: an empty `catch {}` or a `catch` that only logs and continues hides bugs. Catch an error only where you can do something useful with it (show a message, use a fallback, retry); otherwise let it go up, or **rethrow** it with `throw error;`.

## Custom Errors

Create custom error types for specific application needs to provide more context about what went wrong and improve debugging. While JavaScript provides several built-in error types, creating custom errors allows you to handle specific scenarios in your application with more precision and better user experience.

Custom errors extend the base Error class and can include additional properties that provide context about the error. This makes it easier to handle different types of errors appropriately and provide more meaningful feedback to users. They also make debugging easier by providing more specific information about what went wrong.

**Custom Error Benefits:**

- **Extend Error class** to create specialized error types that inherit from the base Error, providing a foundation for custom error handling
- **Add custom properties** to include additional context like field names, error codes, or timestamps that provide more debugging information
- **Provide meaningful messages** with better error descriptions that are specific to your application's domain and user needs
- **Better debugging information** through more specific error handling that includes detailed context about what went wrong and where
- **Application-specific errors** that are tailored to your domain and business logic requirements, making error handling more precise and useful

```javascript
// Base custom error class
class AppError extends Error {
    constructor(message, code, statusCode = 500) {
        super(message);
        this.name = "AppError";
        this.code = code;
        this.statusCode = statusCode;
        this.timestamp = new Date().toISOString();
    }
}

// Validation error
class ValidationError extends AppError {
    constructor(message, field) {
        super(message, 'VALIDATION_ERROR', 400);
        this.name = "ValidationError";
        this.field = field;
    }
}

// Authentication error
class AuthenticationError extends AppError {
    constructor(message = "Authentication failed") {
        super(message, 'AUTHENTICATION_ERROR', 401);
        this.name = "AuthenticationError";
    }
}

// Usage example
function validateUser(userData) {
    if (!userData.email) {
        throw new ValidationError("Email is required", "email");
    }

    if (!userData.email.includes("@")) {
        throw new ValidationError("Invalid email format", "email");
    }

    if (!userData.password || userData.password.length < 8) {
        throw new ValidationError("Password must be at least 8 characters", "password");
    }

    return true;
}

// Error handling
try {
    validateUser({ email: "invalid-email" });
} catch (error) {
    if (error instanceof ValidationError) {
        console.log(`Validation failed for ${error.field}: ${error.message}`);
        // Show field-specific error to user
    } else if (error instanceof AuthenticationError) {
        console.log("Please log in again");
        // Redirect to login page
    } else {
        console.log("An unexpected error occurred");
        // Show generic error message
    }
}
// Output: Validation failed for email: Invalid email format
```

**Wrapping and rethrowing errors.** Sometimes you catch a low-level error (for example, from `JSON.parse`) and want to throw a clearer one. Pass the original error as `cause` (supported since ES2022 / Node.js 16.9) so the real reason is not lost. If you catch an error you cannot handle, rethrow it.

```javascript
function loadConfig(text) {
    try {
        return JSON.parse(text);
    } catch (error) {
        // Wrap the low-level error, keep the original one as `cause`
        throw new Error("Could not load config", { cause: error });
    }
}

try {
    loadConfig("{ broken");
} catch (error) {
    console.log(error.message);               // Could not load config
    console.log("Caused by:", error.cause.message);
    // Caused by: Expected property name or '}' in JSON at position 2 (line 1 column 3)
}

// Handle only the errors you expect, rethrow everything else
// (uses the ValidationError class from the example above)
function parseAge(value) {
    try {
        const age = Number(value);
        if (Number.isNaN(age)) {
            throw new ValidationError("Age must be a number", "age");
        }
        return age;
    } catch (error) {
        if (error instanceof ValidationError) {
            console.log("Fix your input:", error.message);
            return null;
        }
        throw error; // unknown problem: let the caller deal with it
    }
}

console.log(parseAge("abc")); // Fix your input: Age must be a number, then null
```

## Single-Line Comments

Use `//` for single-line comments to explain code logic, document assumptions, and provide context without cluttering the code. Comments should enhance understanding without being redundant, focusing on the "why" behind code decisions rather than simply restating what the code does.

Good comments act as a bridge between the code and the developer's intent, helping others (and your future self) understand the reasoning behind complex logic, business rules, and non-obvious decisions. They should provide value by explaining context that isn't immediately apparent from reading the code itself.

**Comment Best Practices:**

- **Explain complex logic** by documenting why decisions were made rather than simply restating what the code does
- **Document assumptions** to clarify business rules and constraints that affect how the code behaves in different scenarios
- **Provide context** by explaining non-obvious decisions and their implications for future maintenance and understanding
- **Avoid obvious comments** that simply state what the code clearly shows, as they add no value and create maintenance overhead
- **Keep comments updated** to maintain comment accuracy when code changes, ensuring documentation remains relevant and helpful

```javascript
// Calculate discount based on user tier and purchase history
function calculateDiscount(price, userTier, purchaseHistory) {
    let discount = 0;

    // Apply tier-based base discount
    if (userTier === "premium") {
        discount = 0.2; // 20% for premium users
    } else if (userTier === "standard") {
        discount = 0.1; // 10% for standard users
    }

    // Additional discount for loyal customers (5+ purchases)
    if (purchaseHistory && purchaseHistory.length >= 5) {
        discount += 0.05; // Extra 5% for loyalty
    }

    // Cap maximum discount at 30%
    discount = Math.min(discount, 0.3);

    return price * (1 - discount);
}

// Bad comments (obvious)
let x = 5; // Set x to 5
if (x > 0) { // Check if x is greater than 0
    console.log("Positive"); // Log "Positive"
}

// Good comments (explain why)
let retryCount = 5; // Maximum retry attempts for API calls
if (retryCount > 0) { // Only retry if attempts remaining
    console.log("Retrying API call"); // Inform user of retry attempt
}
```

## Multi-Line Comments

Use `/* */` for multi-line comments and documentation blocks, especially for JSDoc format that provides rich documentation for functions and classes. Multi-line comments are particularly useful when you need to provide detailed explanations that span multiple lines or when documenting complex algorithms and business logic.

JSDoc comments are especially valuable as they provide structured documentation that can be processed by documentation generators and IDEs to provide better code intelligence and API documentation. They follow a standardized format that makes it easy to understand function parameters, return values, and usage examples.

**Multi-Line Comment Uses:**

- **Function documentation** using JSDoc format provides structured documentation that integrates with IDEs and documentation generators
- **Algorithm explanations** offer detailed documentation for complex logic that requires comprehensive explanation to understand
- **Block comments** temporarily disable code sections during development (do not commit large blocks of commented-out code: Git already keeps the old versions)
- **JSDoc format** serves as a standard documentation format that integrates seamlessly with development tools and provides better code intelligence
- **Detailed descriptions** provide comprehensive explanations that don't fit comfortably in single-line comments

```javascript
/**
 * Calculates the factorial of a given number using recursion
 * @param {number} n - The number to calculate factorial for
 * @returns {number} The factorial of n
 * @throws {Error} If n is negative
 * @example
 * factorial(5) // returns 120
 * factorial(0) // returns 1
 */
function factorial(n) {
    if (n < 0) {
        throw new Error("Factorial is not defined for negative numbers");
    }

    if (n === 0 || n === 1) {
        return 1;
    }

    return n * factorial(n - 1);
}

/**
 * Processes user data and validates required fields
 * @param {Object} userData - The user data object
 * @param {string} userData.name - User's full name
 * @param {string} userData.email - User's email address
 * @param {number} userData.age - User's age
 * @returns {Object} Processed and validated user data
 * @throws {ValidationError} If required fields are missing or invalid
 */
function processUserData(userData) {
    // Implementation here
}

/*
 * Temporarily disabled feature
 * Will be re-enabled after performance optimization
 *
 * function expensiveCalculation() {
 *     // Complex calculation logic
 * }
 */
```

## Comment Best Practices

Follow these guidelines for effective commenting that improves code maintainability without cluttering the codebase. The goal of commenting is to make code more understandable and maintainable, not to create additional work or confusion.

Effective comments strike a balance between providing necessary context and avoiding redundancy. They should add value by explaining the reasoning behind code decisions, documenting business rules, and providing context that isn't immediately obvious from reading the code. Poor comments can actually make code harder to understand by stating the obvious or providing outdated information.

**Effective Commenting:**

- **Explain "why", not "what"** by documenting the reasoning and decisions behind code choices rather than simply describing what the code does
- **Keep comments current** by updating them when code changes to maintain accuracy and prevent misleading documentation
- **Avoid obvious comments** that simply state what the code clearly shows, as they add no value and create unnecessary maintenance overhead
- **Use clear, concise language** that is direct and understandable in your explanations, making comments accessible to all team members
- **Document complex algorithms** by explaining non-obvious logic and business rules that aren't immediately apparent from reading the code

```javascript
// Bad comments (explain what)
let userName = "John"; // Set userName to "John"
if (userName === "John") { // Check if userName equals "John"
    console.log("Hello John"); // Log "Hello John"
}

// Good comments (explain why) - a separate example, so `let` is not declared twice
userName = "John"; // Default user for testing
if (userName === "John") { // Special handling for admin user
    console.log("Hello John"); // Admin user gets personalized greeting
}

// Document complex business logic
function calculateShippingCost(items, address) {
    let baseCost = 10; // Base shipping cost

    // Apply distance surcharge for remote areas
    if (address.country === "remote") {
        baseCost += 15; // Extra cost for remote delivery
    }

    // Free shipping for orders over $100
    let totalValue = items.reduce((sum, item) => sum + item.price, 0);
    if (totalValue > 100) {
        return 0; // Free shipping
    }

    // Apply weight-based multiplier for heavy items
    let totalWeight = items.reduce((sum, item) => sum + item.weight, 0);
    if (totalWeight > 10) {
        baseCost *= 1.5; // 50% surcharge for heavy packages
    }

    return baseCost;
}
```

## What is JSON?

JSON (JavaScript Object Notation) is a lightweight, human-readable data format widely used for data exchange between web applications and APIs. It was derived from JavaScript but has become a language-independent standard that's supported by virtually all modern programming languages.

JSON's simplicity and readability make it an ideal choice for data exchange in web applications. Unlike XML, JSON is more compact and easier to parse, while still being human-readable. This combination of features has made JSON the de facto standard for REST APIs and web services.

**JSON Characteristics:**

- **Lightweight data format** provides minimal overhead compared to other formats like XML, making it efficient for data transmission
- **Human-readable** format is easy to understand and debug without special tools, enabling quick problem identification
- **Language independent** design works with any programming language, not just JavaScript, ensuring broad compatibility
- **API communication** serves as the standard format for REST APIs and web services across the modern web ecosystem
- **Configuration files** effectively store application settings and configuration data in a structured, readable format

```javascript
// JSON example
{
    "name": "John Doe",
    "age": 30,
    "isActive": true,
    "hobbies": ["reading", "coding", "gaming"],
    "address": {
        "street": "123 Main St",
        "city": "New York",
        "zipCode": "10001"
    }
}
```

## JSON Syntax Rules

JSON has strict syntax rules that must be followed to ensure proper parsing and data exchange. These rules are more restrictive than JavaScript object literals: every valid JSON text is also a valid JavaScript expression, but many JavaScript objects are not valid JSON. Understanding these rules is crucial for working with APIs and avoiding parsing errors.

The strict nature of JSON syntax ensures consistency across different platforms and programming languages. While this might seem limiting compared to JavaScript's flexibility, it makes JSON more reliable and predictable for data exchange between different systems.

**JSON Requirements:**

- **Keys must be strings in double quotes** like `"name"` instead of `name` to ensure consistency across different programming languages
- **Values can be strings, numbers, booleans, null, objects, or arrays** only: no `undefined`, functions, `NaN`/`Infinity` or dates (dates are stored as strings)
- **Strings must use double quotes** like `"hello"`; single quotes `'hello'` are not allowed
- **No trailing commas** are allowed after the last element to prevent parsing errors and maintain strict syntax compliance
- **No comments allowed**: JSON is pure data, so `//` and `/* */` cause a parse error (some tools, like `tsconfig.json` or VS Code settings, accept a "JSON with comments" variant, but `JSON.parse()` does not)
- **Case sensitive** keys mean that `"Name"` and `"name"` are treated as completely different identifiers

```javascript
// Valid JSON
{
    "name": "John",
    "age": 30,
    "isActive": true,
    "hobbies": ["reading", "coding"],
    "address": {
        "street": "123 Main St",
        "city": "New York"
    }
}

// Invalid JSON (common mistakes). Problems:
// 1. name     - key without double quotes
// 2. 'Paris'  - single quotes are not allowed
// 3. // ...   - comments are not allowed
// 4. true,    - trailing comma after the last property
{
    name: "John",
    "city": 'Paris',
    "age": 30, // age in years
    "isActive": true,
}

// Valid JSON values
{
    "string": "Hello World",
    "number": 42,
    "boolean": true,
    "nullValue": null,
    "object": { "key": "value" },
    "array": [1, 2, 3]
}
```

## JSON.parse()

Use `JSON.parse()` to convert JSON strings to JavaScript objects, essential when receiving data from APIs or reading JSON files. This method is the primary way to deserialize JSON data back into JavaScript objects that can be used in your application.

JSON.parse() is a synchronous operation that parses the entire JSON string at once. It's commonly used when working with API responses, reading configuration files, or processing data stored in localStorage. Always wrap JSON.parse() in try/catch blocks to handle potential parsing errors gracefully.

**JSON.parse() Features:**

- **Converts JSON string to object** by transforming string data back into usable JavaScript objects that can be manipulated in your code
- **Throws error for invalid JSON** by failing on syntax errors with descriptive error messages that help identify parsing problems
- **Use try/catch for error handling** to prevent application crashes from malformed JSON and provide graceful error recovery
- **Returns a JavaScript value** (usually an object or array, but `JSON.parse("42")` returns the number `42`) that is ready for immediate use in your application code
- **Common in API responses** as the standard data format for most web APIs, making it essential for modern web development

```javascript
// Parse JSON string
let jsonString = '{"name": "John", "age": 30}';

try {
    let user = JSON.parse(jsonString);
    console.log(user.name); // John
    console.log(user.age);  // 30
} catch (error) {
    console.error("Invalid JSON:", error.message);
}

// Parse API response (browser code)
fetch('/api/user')
    .then(response => response.json()) // Automatically parses JSON
    .then(data => console.log(data))
    .catch(error => console.error("Error:", error));

// Parse with error handling
function parseJSONSafely(jsonString) {
    try {
        return JSON.parse(jsonString);
    } catch (error) {
        console.error("JSON parsing failed:", error.message);
        return null; // Return fallback value
    }
}

// Usage
let userData = parseJSONSafely('{"name": "John"}');
if (userData) {
    console.log("User loaded:", userData.name);
} else {
    console.log("Failed to parse user data");
}
```

## JSON.stringify()

Use `JSON.stringify()` to convert JavaScript objects to JSON strings, necessary when sending data to APIs or storing data in localStorage. This method serializes JavaScript objects into JSON format, making them suitable for transmission over networks or storage in text-based systems.

JSON.stringify() handles complex nested structures automatically, converting objects, arrays, and primitive values into their JSON equivalents. It also provides options for customizing the output, such as pretty printing for readability or filtering out certain properties.

**JSON.stringify() Features:**

- **Converts object to JSON string** by transforming JavaScript data into JSON format suitable for transmission and storage
- **Handles nested objects and arrays** through recursive conversion of complex data structures into valid JSON format
- **Customizable output** provides pretty printing and filtering options to control how the JSON string is formatted
- **Used for API requests** to send data to servers in the standard JSON format expected by most web services
- **localStorage storage** enables data persistence in browser storage systems by converting objects to storable strings

```javascript
let user = {
    name: "John",
    age: 30,
    isActive: true,
    hobbies: ["reading", "coding"],
    address: {
        street: "123 Main St",
        city: "New York"
    }
};

// Basic stringify
let jsonString = JSON.stringify(user);
console.log(jsonString);
// {"name":"John","age":30,"isActive":true,"hobbies":["reading","coding"],"address":{"street":"123 Main St","city":"New York"}}

// Pretty print with indentation
let prettyJson = JSON.stringify(user, null, 2);
console.log(prettyJson);
/*
{
  "name": "John",
  "age": 30,
  "isActive": true,
  "hobbies": [
    "reading",
    "coding"
  ],
  "address": {
    "street": "123 Main St",
    "city": "New York"
  }
}
*/

// Send to API (browser code)
fetch('/api/user', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(user)
});

// Store in localStorage (browser storage that keeps only strings)
localStorage.setItem('userData', JSON.stringify(user));

// Retrieve from localStorage
let storedUser = JSON.parse(localStorage.getItem('userData'));
```

**What `JSON.stringify()` drops or changes.** JSON supports fewer types than JavaScript, so some values are lost silently:

```javascript
const data = {
    name: "John",
    password: undefined,                          // undefined -> property removed
    greet() { return "hi"; },                     // function -> property removed
    createdAt: new Date("2026-01-15T10:00:00Z"),  // Date -> ISO string
    score: NaN,                                   // NaN / Infinity -> null
    tags: [undefined, () => 1, "js"]              // inside arrays -> null
};

const json = JSON.stringify(data);
console.log(json);
// {"name":"John","createdAt":"2026-01-15T10:00:00.000Z","score":null,"tags":[null,null,"js"]}

const restored = JSON.parse(json);
console.log(typeof restored.createdAt); // string (not a Date!) - use new Date(restored.createdAt)
```

## JSON in API Communication

JSON is the standard format for modern web APIs, enabling seamless data exchange between frontend and backend systems. Its adoption as the primary data format for REST APIs has made it essential for web development, providing a consistent way to structure and transmit data across different platforms and programming languages.

The widespread adoption of JSON in API communication has created a standardized ecosystem where frontend and backend developers can work with the same data format. This consistency reduces integration complexity and makes it easier to work with third-party APIs and services.

**API Communication Benefits:**

- **REST API standard** is widely adopted across the web development ecosystem, making JSON the universal language for data exchange
- **Request/response format** provides consistent data structure for all API interactions, simplifying integration between different systems
- **Easy to work with** through simple parsing and generation with built-in JavaScript methods, reducing development complexity
- **Universal support** ensures compatibility with all modern programming languages and platforms, enabling seamless cross-platform development
- **Human readable** format makes debugging and testing straightforward without requiring special tools or parsers

```javascript
// API request with JSON
async function createUser(userData) {
    try {
        const response = await fetch('/api/users', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Authorization': 'Bearer ' + token // token: your login token, defined elsewhere
            },
            body: JSON.stringify(userData)
        });

        if (!response.ok) {
            throw new Error('Failed to create user');
        }

        const newUser = await response.json();
        return newUser;
    } catch (error) {
        console.error('Error creating user:', error);
        throw error;
    }
}

// API response handling
async function fetchUsers() {
    try {
        const response = await fetch('/api/users');
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        const users = await response.json();
        return users;
    } catch (error) {
        console.error('Failed to fetch users:', error);
        return []; // Return empty array on error
    }
}

// Usage
const userData = {
    name: "John Doe",
    email: "john@example.com",
    age: 30
};

createUser(userData)
    .then(newUser => {
        console.log('User created:', newUser);
    })
    .catch(error => {
        console.error('Creation failed:', error.message);
    });
```

## Common Beginner Mistakes

- **Empty or "log-only" `catch` blocks:** `catch (e) {}` hides the real problem. Handle the error, or rethrow it with `throw error;`.
- **Throwing strings:** `throw "Wrong input"` has no stack trace. Always throw `Error` objects: `throw new Error("Wrong input")`.
- **Calling `JSON.parse()` on something that is already an object** (or on `undefined`): `JSON.parse({})` throws a SyntaxError. Parse only strings that contain JSON.
- **Writing JSON like JavaScript:** single quotes, comments or a trailing comma make `JSON.parse()` fail.
- **Expecting `JSON.stringify()` to keep everything:** `undefined` and functions disappear, a `Date` becomes a string.
- **Following old ESLint tutorials:** `.eslintrc` files are ignored by ESLint 10; use `eslint.config.js`.

## Summary

You've learned essential practices for writing quality JavaScript code that is maintainable, readable, and robust. These skills are crucial for professional development and team collaboration.

**Key Concepts Covered:**

- Code style improves readability and maintainability through consistent formatting
- Error handling prevents crashes and improves user experience
- Comments document code logic and business decisions
- JSON enables seamless data exchange with APIs and services

**Key Takeaways:**

- Use consistent naming conventions and formatting throughout your codebase
- Implement proper error handling with try/catch blocks and custom errors
- Write meaningful comments that explain "why" rather than "what"
- Master JSON for API communication and data persistence
- Use linting (ESLint) and formatting (Prettier) tools to maintain code quality automatically

These practices form the foundation for professional JavaScript development and are essential for building scalable, maintainable applications.

## Practical Exercises

### Exercise 1: Simple Error Handling

Create a function that divides two numbers and handles the error when dividing by zero.

- **Solution**

```javascript
// Function with error handling
function divide(a, b) {
    try {
        if (b === 0) {
            throw new Error("Cannot divide by zero");
        }
        return a / b;
    } catch (error) {
        console.log("Error:", error.message);
        return null;
    }
}

// Test the function
console.log(divide(10, 2)); // 5
console.log(divide(10, 0)); // prints "Error: Cannot divide by zero", then null
```

- **Expected output:**

```plaintext
5
Error: Cannot divide by zero
null
```

### Exercise 2: Input Validation

Create a function that validates if a number is positive and handles invalid input.

- **Solution**

```javascript
// Input validation function
function validatePositiveNumber(input) {
    try {
        const number = Number(input);

        if (isNaN(number)) {
            throw new Error("Input is not a valid number");
        }

        if (number <= 0) {
            throw new Error("Number must be positive");
        }

        return true;
    } catch (error) {
        console.log("Validation error:", error.message);
        return false;
    }
}

// Test the function
console.log(validatePositiveNumber(5)); // true
console.log(validatePositiveNumber(-3)); // false
console.log(validatePositiveNumber("abc")); // false
```

- **Expected output:**

```plaintext
true
Validation error: Number must be positive
false
Validation error: Input is not a valid number
false
```

### Exercise 3: Simple JSON Parsing

Create a function that safely parses JSON and handles parsing errors.

- **Solution**

```javascript
// Safe JSON parsing function
function safeParseJSON(jsonString) {
    try {
        return JSON.parse(jsonString);
    } catch (error) {
        console.log("JSON parsing error:", error.message);
        return null;
    }
}

// Test the function
const validJSON = '{"name": "John", "age": 30}';
const invalidJSON = '{"name": "John", "age":}';

console.log(safeParseJSON(validJSON)); // { name: 'John', age: 30 }
console.log(safeParseJSON(invalidJSON)); // null
```

- **Expected output (Node.js 24):**

```plaintext
{ name: 'John', age: 30 }
JSON parsing error: Unexpected token '}', ..."n", "age":}" is not valid JSON
null
```

### Exercise 4: Array Access with Error Handling

Create a function that safely accesses an array element and handles index errors.

- **Solution**

```javascript
// Safe array access function
function safeArrayAccess(array, index) {
    try {
        if (!Array.isArray(array)) {
            throw new Error("First parameter must be an array");
        }

        if (index < 0 || index >= array.length) {
            throw new Error("Index is out of bounds");
        }

        return array[index];
    } catch (error) {
        console.log("Array access error:", error.message);
        return null;
    }
}

// Test the function
const numbers = [1, 2, 3, 4, 5];
console.log(safeArrayAccess(numbers, 2)); // 3
console.log(safeArrayAccess(numbers, 10)); // null
console.log(safeArrayAccess("not an array", 0)); // null
```

- **Expected output:**

```plaintext
3
Array access error: Index is out of bounds
null
Array access error: First parameter must be an array
null
```

### Exercise 5: Function with Multiple Error Checks

Create a function that validates user input and handles multiple types of errors.

- **Solution**

```javascript
// User input validation function
function validateUserInput(name, age) {
    try {
        // Check if name is provided
        if (!name || name.trim() === "") {
            throw new Error("Name is required");
        }

        // Check if age is provided
        if (age === undefined || age === null) {
            throw new Error("Age is required");
        }

        // Check if age is a number
        const ageNumber = Number(age);
        if (isNaN(ageNumber)) {
            throw new Error("Age must be a number");
        }

        // Check if age is positive
        if (ageNumber < 0) {
            throw new Error("Age cannot be negative");
        }

        return { name: name.trim(), age: ageNumber };
    } catch (error) {
        console.log("Validation error:", error.message);
        return null;
    }
}

// Test the function
console.log(validateUserInput("John", 25)); // { name: 'John', age: 25 }
console.log(validateUserInput("", 30)); // null
console.log(validateUserInput("Jane", "abc")); // null
```

- **Expected output:**

```plaintext
{ name: 'John', age: 25 }
Validation error: Name is required
null
Validation error: Age must be a number
null
```

---

## Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

### Quiz 5: Code Quality, Errors and JSON

#### Question 1 (Single choice)

What will this code print?

```javascript
const data = { a: undefined, b: () => 1, c: NaN, d: [undefined, 2] };
console.log(JSON.stringify(data));
```

- [ ] `{"a":undefined,"c":NaN,"d":[undefined,2]}`
- [ ] `{"c":NaN,"d":[2]}`
- [ ] `{"a":null,"b":null,"c":null,"d":[null,2]}`
- [ ] `{"c":null,"d":[null,2]}`

#### Question 2 (Multiple choice)

Which of the following are recommended error-handling practices?

- [ ] Use an empty catch block so the app never stops
- [ ] Throw Error objects (e.g. new Error("...")) rather than plain strings
- [ ] Catch every error at the lowest level and only log it
- [ ] When wrapping a low-level error in a clearer one, keep the original via the cause option
- [ ] Re-throw errors that the current code cannot meaningfully handle

#### Question 3 (Single choice)

What will this code print?

```javascript
try {
  JSON.parse("{'id': 1}");
} catch (e) {
  console.log(e.name);
}
```

- [ ] `RangeError`
- [ ] `ReferenceError`
- [ ] `TypeError`
- [ ] `SyntaxError`

#### Question 4 (Multiple choice)

Which of these strings would `JSON.parse()` accept without throwing?

- [ ] `'{"a": 1 /* id */}'`
- [ ] `'{"count": 1,}'`
- [ ] `"{'name': 'Ann'}"`
- [ ] `'[1, "two", null, true]'`
- [ ] `'{"name": "Ann", "tags": []}'`

#### Question 5 (Single choice)

Your team keeps arguing about quotes, semicolons and line breaks, and wants a tool that automatically rewrites files into one consistent layout. Which tool is designed for exactly that?

- [ ] Prettier
- [ ] A pre-commit hook alone, without any other tool
- [ ] JSDoc
- [ ] ESLint with the "no-unused-vars" rule

#### Question 6 (Single choice)

You are adding a class that models a customer order and a fixed configuration value for the maximum number of items. Which pair of names follows common JavaScript conventions?

- [ ] `class CUSTOMER_ORDER` and `const MaxOrderItems`
- [ ] `class CustomerOrder` and `const MAX_ORDER_ITEMS`
- [ ] `class customer_order` and `const max_order_items`
- [ ] `class customerOrder` and `const maxOrderItems`

#### Question 7 (Single choice)

What will this code print?

```javascript
function run() {
  try {
    return "from try";
  } finally {
    console.log("cleanup");
  }
}
console.log(run());
```

- [ ] `"cleanup"`, then `"from try"`
- [ ] Only `"cleanup"`
- [ ] `"from try"`, then `"cleanup"`
- [ ] Only `"from try"` (finally is skipped after return)