# Lesson 4. JavaScript Async Programming: Callbacks, Promises and its methods, Async/Await

## Summary

Asynchronous programming is fundamental to JavaScript development, enabling non-blocking operations that keep applications responsive. This article covers the three main approaches to handling asynchronous operations: callbacks, promises, and async/await. Understanding these patterns is essential for building modern web applications that can handle network requests, file operations, and other time-consuming tasks without freezing the user interface.

## Plan

- Introduction
- How JavaScript Runs Async Code (Event Loop)
- What are Callbacks?
- Callback Examples
- Callback Hell Problem
- Introduction to Promises
- Promise Methods - .then() and .catch()
- Promise Methods - .finally()
- Promise.all()
- Promise.race() and Promise.allSettled()
- Promise.any()
- Introduction to Async/Await
- Error Handling with Async/Await
- Async/Await with Loops
- When to Use What?
- Common Beginner Mistakes
- Summary
- Practical Exercises
- Self-check Quiz

---

## Introduction

Asynchronous programming is fundamental to JavaScript development, enabling non-blocking operations that keep applications responsive. This article covers the three main approaches to handling asynchronous operations: callbacks, promises, and async/await. Understanding these patterns is essential for building modern web applications that can handle network requests, file operations, and other time-consuming tasks without freezing the user interface.

> **In simple words:** you order coffee at a café. A *synchronous* barista would serve you and make everyone else wait in silence until your coffee is ready. An *asynchronous* barista takes your order, gives you a buzzer (a **Promise**), and serves the next customer; when your coffee is ready, the buzzer rings and you pick it up (`**.then()**` or `**await**`). JavaScript works like the second barista.

**Key terms:** *synchronous* code runs line by line, each line waits for the previous one; *asynchronous* code starts a long operation (a timer, a network request, reading a file) and continues with other work, handling the result later; *non-blocking* means the program is not frozen while waiting.

> **Warning — About the examples in this lesson.** Many examples use placeholder URLs like `/api/users` and helper functions like `fetchUser()`, `getData()` or `readFile()` that you would have in a real project. They show the *pattern* and will not run as-is (in Node.js, `fetch('/api/data')` fails with `TypeError: Failed to parse URL`). The examples in "How JavaScript Runs Async Code", "Promise.any()", "Async/Await with Loops" (the `forEach` trap) and all Practical Exercises are fully runnable. To try a real request, use a free test API: `fetch("https://jsonplaceholder.typicode.com/users/1")`.

## How JavaScript Runs Async Code (Event Loop)

JavaScript is **single-threaded**: it executes only one piece of code at a time. Long operations (timers, network, files) are handed over to the browser or Node.js, and when they finish, their callbacks are put into a queue. The **event loop** takes callbacks from the queues and runs them — but only when the current synchronous code has finished.

There are two main queues: the **microtask queue** (promise callbacks — `.then`, `.catch`, code after `await`) and the **task queue** (`setTimeout`, `setInterval`, I/O). After each piece of synchronous code, all microtasks run first, then the next task:

```javascript
console.log("1. Start");

setTimeout(() => {
    console.log("4. setTimeout callback (task queue)");
}, 0); // even with 0 ms, it waits for the current code and all microtasks

Promise.resolve().then(() => {
    console.log("3. Promise callback (microtask queue)");
});

console.log("2. End");

// Output:
// 1. Start
// 2. End
// 3. Promise callback (microtask queue)
// 4. setTimeout callback (task queue)
```

## What are Callbacks?

Callbacks are functions passed as arguments to other functions that are executed after an operation completes. They are fundamental to JavaScript's asynchronous nature and enable non-blocking, event-driven programming. Note that a callback is not always asynchronous: the callback of `array.map()` runs immediately (synchronously), while the callback of `setTimeout()` runs later (asynchronously).

**Key Characteristics:**

- **Functions passed as arguments** are received and called by other functions, enabling flexible programming patterns
- **Executed after operation completes** means they run when the operation finishes, providing a way to handle results
- **Enable asynchronous programming** by allowing non-blocking operations that don't freeze the user interface
- **Used in array methods and event handlers** throughout JavaScript, making them fundamental to the language
- **Foundation for higher-order functions** that enable functional programming patterns and advanced JavaScript techniques

Callbacks are the building blocks of asynchronous JavaScript and are used everywhere from array methods to event handling and API calls.

```javascript
// Basic callback example
function processData(data, callback) {
    // Simulate processing time
    setTimeout(() => {
        const result = data.toUpperCase();
        callback(null, result); // Error-first callback pattern:
    }, 1000);                   // the 1st argument is an error (null = no error), the 2nd is the result
}

// Using the callback
processData("hello", (error, result) => {
    if (error) {
        console.error("Error:", error);
    } else {
        console.log("Result:", result); // "HELLO"
    }
});
// After 1 second: Result: HELLO
```

## Callback Examples

Callbacks are used throughout JavaScript for various operations, from simple array processing to complex asynchronous workflows.

**Common Callback Use Cases:**

- **Array methods** like map, filter, forEach, and reduce use callbacks to transform and process array elements
- **Event handlers** for click, load, submit, and input events use callbacks to respond to user interactions
- **Timers** such as setTimeout and setInterval use callbacks to execute code after specified delays
- **AJAX requests** (requests to a server made from JavaScript without reloading the page) traditionally used success and error callbacks; the modern `fetch()` returns a Promise instead
- **File operations** use read and write callbacks to handle file system operations asynchronously
- **Database operations** use query result callbacks to process database query results when they become available

```javascript
// Array methods with callbacks
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(num => num * 2);
const evens = numbers.filter(num => num % 2 === 0);
const sum = numbers.reduce((total, num) => total + num, 0);

numbers.forEach((num, index) => {
    console.log(`Index ${index}: ${num}`);
});

// Event handlers (browser only: `document` does not exist in Node.js)
const button = document.getElementById('myButton');
button.addEventListener('click', function(event) {
    console.log('Button clicked!', event.target);
});

// Timers
setTimeout(function() {
    console.log('Delayed message after 2 seconds');
}, 2000);

const intervalId = setInterval(function() {
    console.log('Repeating message every 3 seconds');
}, 3000);
// setInterval runs forever until you stop it: clearInterval(intervalId);

// fetch() returns a Promise; the callbacks are passed to .then()/.catch()
fetch('/api/data')
    .then(response => response.json())
    .then(data => console.log('Data received:', data))
    .catch(error => console.error('Error:', error));

// Custom callback functions
function fetchUserData(userId, onSuccess, onError) {
    fetch(`/api/users/${userId}`)
        .then(response => {
            if (!response.ok) {
                throw new Error('User not found');
            }
            return response.json();
        })
        .then(data => onSuccess(data))
        .catch(error => onError(error));
}

// Usage
fetchUserData(
    123,
    (user) => console.log('User loaded:', user),
    (error) => console.error('Failed to load user:', error)
);
```

Callbacks provide a flexible way to handle asynchronous operations and are the foundation for more advanced patterns.

## Callback Hell Problem

Nested callbacks can create unreadable and hard-to-maintain code, especially when dealing with multiple dependent asynchronous operations. This pattern is known as "callback hell" or "pyramid of doom."

**Problems with Callback Hell:**

- **Deeply nested callbacks** make code hard to read as the indentation and complexity increase with each level
- **Hard to maintain** because deeply nested callbacks are difficult to modify or debug when requirements change
- **Difficult error handling** becomes complex when errors can occur at multiple levels of nested callbacks
- **Complex control flow** makes the logic hard to follow as the execution path becomes convoluted
- **Hard to debug** because stack traces become confusing and don't clearly show the execution flow

```javascript
// Callback hell example
getData(function(a) {
    getMoreData(a, function(b) {
        getEvenMoreData(b, function(c) {
            getFinalData(c, function(d) {
                // Deep nesting - hard to read!
                console.log('Final result:', d);
            });
        });
    });
});

// Better approach with named functions
function handleFinalData(d) {
    console.log('Final result:', d);
}

function handleEvenMoreData(c) {
    getFinalData(c, handleFinalData);
}

function handleMoreData(b) {
    getEvenMoreData(b, handleEvenMoreData);
}

function handleData(a) {
    getMoreData(a, handleMoreData);
}

getData(handleData);

// Even better with error handling
// (an alternative version of the same functions, now with error-first callbacks)
function handleData(error, a) {
    if (error) {
        console.error('Error getting data:', error);
        return;
    }
    getMoreData(a, handleMoreData);
}

function handleMoreData(error, b) {
    if (error) {
        console.error('Error getting more data:', error);
        return;
    }
    getEvenMoreData(b, handleEvenMoreData);
}

function handleEvenMoreData(error, c) {
    if (error) {
        console.error('Error getting even more data:', error);
        return;
    }
    getFinalData(c, handleFinalData);
}

function handleFinalData(error, d) {
    if (error) {
        console.error('Error getting final data:', error);
        return;
    }
    console.log('Final result:', d);
}

getData(handleData);
```

While named functions help, promises and async/await provide even better solutions for complex asynchronous code.

## Introduction to Promises

Promises represent the eventual completion or failure of an asynchronous operation. They provide a cleaner way to handle asynchronous operations compared to callbacks and offer better error handling and chaining capabilities.

**Promise Characteristics:**

- **Represents future value** as a placeholder for a value that will be available later when the operation completes
- **Three states** include pending (initial state), fulfilled (success), and rejected (error) that represent the promise lifecycle
- **Cannot change state once settled**: once a promise is *settled* (fulfilled or rejected), its state and value never change; calling `resolve`/`reject` again does nothing
- **Better error handling**: Centralized error management
- **Chainable operations**: Enable method chaining

```javascript
// Creating a Promise
const myPromise = new Promise((resolve, reject) => {
    // Asynchronous operation
    setTimeout(() => {
        const success = Math.random() > 0.5;
        if (success) {
            resolve('Operation successful!');
        } else {
            reject(new Error('Operation failed!'));
        }
    }, 1000);
});

// Promise states
console.log(myPromise); // Promise { <pending> }

// After 1 second, console.log(myPromise) would show:
// Promise { 'Operation successful!' }
// or
// Promise { <rejected> Error: Operation failed! ... }

// Using the promise
myPromise
    .then(result => {
        console.log('Success:', result);
    })
    .catch(error => {
        console.error('Error:', error.message);
    });

// Promise with different data types
const dataPromise = new Promise((resolve, reject) => {
    setTimeout(() => {
        resolve({
            id: 1,
            name: 'John Doe',
            email: 'john@example.com'
        });
    }, 500);
});

const errorPromise = new Promise((resolve, reject) => {
    setTimeout(() => {
        reject(new Error('Network timeout'));
    }, 1000);
});

// Always handle rejections! Without this .catch(), Node.js (v15+) prints
// the error and STOPS the whole program ("unhandled promise rejection").
errorPromise.catch(error => console.error('Handled:', error.message)); // Handled: Network timeout
```

Promises provide a foundation for more advanced asynchronous patterns and are essential for modern JavaScript development.

## Promise Methods - .then() and .catch()

The `.then()` method handles successful promise resolution, while `.catch()` handles promise rejections. These methods enable clean error handling and method chaining.

**Method Characteristics:**

- **.then()**: Handles fulfilled promises, can return values or new promises
- **.catch()**: Handles rejected promises, catches errors in the chain
- **Both return new promises**: Enable method chaining
- **Enable method chaining**: Create readable async workflows
- **Clean error handling**: Centralized error management

```javascript
// Basic Promise handling
fetch('/api/users')
    .then(response => {
        if (!response.ok) {
            throw new Error('Network response was not ok');
        }
        return response.json();
    })
    .then(data => {
        console.log('Users:', data);
        return data.length;
    })
    .then(count => {
        console.log('Total users:', count);
    })
    .catch(error => {
        console.error('Error:', error.message);
    });

// Multiple .then() calls with data transformation
getUserId()
    .then(id => {
        console.log('Got user ID:', id);
        return getUserData(id);
    })
    .then(user => {
        console.log('Got user data:', user);
        return getPosts(user.id);
    })
    .then(posts => {
        console.log('Got user posts:', posts);
        return getComments(posts[0].id);
    })
    .then(comments => {
        console.log('Got comments:', comments);
    })
    .catch(error => {
        console.error('Error in chain:', error);
    });

// Promise with error handling
function fetchUserData(userId) {
    return fetch(`/api/users/${userId}`)
        .then(response => {
            if (response.status === 404) {
                throw new Error('User not found');
            }
            if (!response.ok) {
                throw new Error('Failed to fetch user');
            }
            return response.json();
        })
        .then(user => {
            // Validate user data
            if (!user.email) {
                throw new Error('Invalid user data');
            }
            return user;
        });
}

// Usage
fetchUserData(123)
    .then(user => console.log('User loaded:', user))
    .catch(error => console.error('Failed to load user:', error.message));
```

These methods form the foundation of promise-based asynchronous programming and enable complex data processing workflows.

## Promise Methods - .finally()

The `.finally()` method executes regardless of whether the promise is fulfilled or rejected. It's useful for cleanup operations that should run whether an operation succeeds or fails.

**Method Characteristics:**

- **Always executes**: Runs when the promise before it settles — after success or failure
- **Useful for cleanup**: Perfect for cleanup operations
- **Doesn't receive promise value**: No access to resolved/rejected value
- **Passes the result through**: Returns a new promise with the same value or error as before (unless the `finally` callback itself throws), so chaining continues
- **Runs in order**: Executes after the promise settles

```javascript
let isLoading = true;
let connection = null;

fetch('/api/data')
    .then(response => response.json())
    .then(data => {
        console.log('Data loaded:', data);
        return processData(data);
    })
    .then(processedData => {
        console.log('Data processed:', processedData);
        return saveData(processedData);
    })
    .catch(error => {
        console.error('Error loading data:', error);
        return null;
    })
    .finally(() => {
        isLoading = false;
        hideLoadingSpinner();
        closeConnection();
        console.log('Cleanup completed');
    });

// Multiple cleanup operations
function processData() {
    return new Promise((resolve, reject) => {
        // Simulate data processing
        setTimeout(() => {
            const success = Math.random() > 0.3;
            if (success) {
                resolve('Data processed successfully');
            } else {
                reject(new Error('Processing failed'));
            }
        }, 2000);
    });
}

processData()
    .then(result => {
        console.log('Processing result:', result);
        return saveResult(result);
    })
    .catch(error => {
        console.error('Processing error:', error);
        return logError(error);
    })
    .finally(() => {
        closeDatabaseConnection();
        clearTemporaryFiles();
        resetUI();
        console.log('All cleanup operations completed');
    });

// The same idea with async/await: try...catch...finally (covered below)
async function fetchWithCleanup(url) {
    let response;
    try {
        response = await fetch(url);
        return await response.json();
    } catch (error) {
        console.error('Fetch error:', error);
        throw error;
    } finally {
        // Cleanup that always runs
        if (response) {
            console.log('Response received, cleaning up...');
        }
        console.log('Cleanup completed');
    }
}
```

The `.finally()` method ensures that cleanup operations always run, making your code more robust and reliable.

## Promise.all()

`Promise.all()` waits for all promises to resolve or any to reject. It's useful when you need to wait for multiple asynchronous operations to complete before proceeding.

**Method Characteristics:**

- **Waits for all promises**: All must resolve successfully
- **Returns array of results**: Results in the same order as input promises
- **Fails if any promise rejects**: Fails fast on first rejection
- **Maintains order of results**: Results match input order
- **Useful for parallel operations**: The operations run at the same time — they start when the promises are created; `Promise.all()` only waits for them. (After a rejection, the other operations are not cancelled, their results are just ignored)

```javascript
// Multiple API calls
const userPromise = fetch('/api/user/1').then(r => r.json());
const postsPromise = fetch('/api/posts').then(r => r.json());
const commentsPromise = fetch('/api/comments').then(r => r.json());

Promise.all([userPromise, postsPromise, commentsPromise])
    .then(([user, posts, comments]) => {
        console.log('User:', user);
        console.log('Posts:', posts);
        console.log('Comments:', comments);
        // All data loaded successfully
        return { user, posts, comments };
    })
    .catch(error => {
        console.error('One or more requests failed:', error);
    });

// Parallel file operations
// readFile = a function that returns a promise,
// e.g. in Node.js: const { readFile } = require('node:fs/promises');
const files = ['file1.txt', 'file2.txt', 'file3.txt'];
const filePromises = files.map(file => readFile(file));

Promise.all(filePromises)
    .then(contents => {
        console.log('All files read:', contents);
        return contents.join('\n');
    })
    .then(combinedContent => {
        console.log('Combined content:', combinedContent);
    })
    .catch(error => {
        console.error('Error reading files:', error);
    });

// Database operations
async function loadUserDashboard(userId) {
    try {
        const [user, orders, notifications, settings] = await Promise.all([
            fetchUser(userId),
            fetchUserOrders(userId),
            fetchUserNotifications(userId),
            fetchUserSettings(userId)
        ]);

        return {
            user,
            orders,
            notifications,
            settings,
            lastUpdated: new Date()
        };
    } catch (error) {
        console.error('Failed to load dashboard:', error);
        throw error;
    }
}

// Usage
loadUserDashboard(123)
    .then(dashboard => {
        console.log('Dashboard loaded:', dashboard);
        renderDashboard(dashboard);
    })
    .catch(error => {
        console.error('Dashboard loading failed:', error);
        showErrorMessage('Failed to load dashboard');
    });
```

`Promise.all()` is essential for parallel operations where you need all results to proceed.

## Promise.race() and Promise.allSettled()

`Promise.race()` returns the first settled promise, while `Promise.allSettled()` waits for all promises to settle regardless of success or failure.

**Method Characteristics:**

- **Promise.race()**: First to settle wins (resolve or reject)
- **Promise.allSettled()**: All must settle (success or failure)
- **Different use cases**: Choose based on requirements
- **Race for timeouts**: Implement timeout patterns
- **AllSettled for partial success**: Handle mixed success/failure scenarios; it never rejects, each result is `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`

```javascript
// Promise.race() - timeout example
const timeoutPromise = new Promise((_, reject) => {
    setTimeout(() => reject(new Error('Request timeout')), 5000);
});

const dataPromise = fetch('/api/slow-data').then(r => r.json());

Promise.race([dataPromise, timeoutPromise])
    .then(data => {
        console.log('Data received:', data);
    })
    .catch(error => {
        if (error.message === 'Request timeout') {
            console.error('Request timed out');
        } else {
            console.error('Request failed:', error);
        }
    });

// Tip: for fetch timeouts, modern code can also use
// fetch(url, { signal: AbortSignal.timeout(5000) }) — it really cancels the request.

// Promise.race() - multiple data sources
const primarySource = fetch('/api/primary-data').then(r => r.json());
const fallbackSource = fetch('/api/fallback-data').then(r => r.json());

Promise.race([primarySource, fallbackSource])
    .then(data => {
        console.log('Data from fastest source:', data);
    })
    .catch(error => {
        // race() rejects if the FIRST settled promise rejects,
        // even if the other source would succeed later. Use Promise.any() for "first success".
        console.error('The fastest source failed:', error);
    });

// Promise.allSettled() - partial success
const promises = [
    fetch('/api/data1').then(r => r.json()),
    fetch('/api/data2').then(r => r.json()),
    fetch('/api/data3').then(r => r.json())
];

Promise.allSettled(promises)
    .then(results => {
        const successful = [];
        const failed = [];

        results.forEach((result, index) => {
            if (result.status === 'fulfilled') {
                console.log(`Data ${index + 1}:`, result.value);
                successful.push(result.value);
            } else {
                console.error(`Data ${index + 1} failed:`, result.reason);
                failed.push({ index: index + 1, error: result.reason });
            }
        });

        return { successful, failed };
    })
    .then(summary => {
        console.log('Summary:', summary);
    });

// Mixed success/failure handling
async function loadPartialData() {
    const results = await Promise.allSettled([
        fetchUser(1),
        fetchUser(2),
        fetchUser(999), // This will fail
        fetchUser(3)
    ]);

    const users = results
        .filter(result => result.status === 'fulfilled')
        .map(result => result.value);

    const errors = results
        .filter(result => result.status === 'rejected')
        .map(result => result.reason);

    return { users, errors };
}
```

These methods provide different strategies for handling multiple promises based on your specific requirements.

## Promise.any()

`Promise.any()` (ES2021) resolves with the **first fulfilled** promise and ignores rejections. It rejects only if *all* promises reject — with an `AggregateError` that contains all errors in `error.errors`. Use it for "try several sources, take the first that works".

Runnable comparison of all four methods:

```javascript
// Helper: a promise that resolves (or rejects) after `ms` milliseconds
const delay = (ms, value, fail = false) =>
    new Promise((resolve, reject) =>
        setTimeout(() => (fail ? reject(new Error(value)) : resolve(value)), ms)
    );

const fast = () => delay(100, "fast");
const slow = () => delay(300, "slow");
const broken = () => delay(200, "broken", true);

async function compare() {
    console.log(await Promise.all([fast(), slow()])); // ["fast", "slow"]

    try {
        await Promise.all([fast(), broken(), slow()]);
    } catch (error) {
        console.log("all rejected:", error.message); // all rejected: broken
    }

    console.log(await Promise.allSettled([fast(), broken()]));
    // [ { status: "fulfilled", value: "fast" },
    //   { status: "rejected", reason: Error: broken ... } ]

    console.log(await Promise.race([slow(), fast()]));  // "fast"
    console.log(await Promise.any([broken(), slow()])); // "slow" (the rejection is ignored)

    try {
        await Promise.any([broken(), delay(50, "also broken", true)]);
    } catch (error) {
        console.log(error.name, error.errors.map(e => e.message));
        // AggregateError ["broken", "also broken"]
    }
}

compare();
```

## Introduction to Async/Await

Async/await is syntactic sugar that makes asynchronous code look synchronous. This modern syntax makes working with promises much more readable and easier to understand.

**Async/Await Characteristics:**

- **Syntactic sugar over Promises**: Under the hood, it's still promises
- **Makes async code look synchronous**: Easier to read and understand
- **async function declaration**: Functions that can use `await`; an `async` function **always returns a Promise** (`async function f() { return 5 }` → `f()` gives `Promise { 5 }`)
- **await keyword**: Pauses *this async function* (not the whole program) until the promise settles; returns the value, or **throws** the error if the promise rejects
- **Easier to read and debug**: More intuitive than promise chains

```javascript
// Promise syntax
function fetchUserData() {
    return fetch('/api/user/1')
        .then(response => response.json())
        .then(user => {
            return fetch(`/api/posts/${user.id}`)
                .then(response => response.json())
                .then(posts => {
                    return fetch(`/api/comments/${user.id}`)
                        .then(response => response.json())
                        .then(comments => {
                            return { user, posts, comments };
                        });
                });
        });
}

// Async/await syntax
async function fetchUserData() {
    const userResponse = await fetch('/api/user/1');
    const user = await userResponse.json();

    const postsResponse = await fetch(`/api/posts/${user.id}`);
    const posts = await postsResponse.json();

    const commentsResponse = await fetch(`/api/comments/${user.id}`);
    const comments = await commentsResponse.json();

    return { user, posts, comments };
}

// Usage
fetchUserData()
    .then(data => console.log('User data:', data))
    .catch(error => console.error('Error:', error));

// Async function with error handling
async function processUserData(userId) {
    try {
        const user = await fetchUser(userId);
        const posts = await fetchUserPosts(user.id);
        const comments = await fetchUserComments(user.id);

        return {
            user,
            posts,
            comments,
            totalPosts: posts.length,
            totalComments: comments.length
        };
    } catch (error) {
        console.error('Error processing user data:', error);
        throw new Error(`Failed to process user ${userId}: ${error.message}`);
    }
}
```

Async/await makes complex asynchronous operations much more readable and maintainable.

**Where can you use `await`?** Inside `async` functions. *Top-level* `await` (outside any function) works only in ES modules (`.mjs` files, `"type": "module"` in `package.json`, or a `.js` file that Node.js auto-detects as a module) and in the browser DevTools console. In classic CommonJS code, wrap it in an `async` function.

## Error Handling with Async/Await

Use try/catch blocks for error handling in async/await functions, providing a familiar and clean way to handle errors.

**Error Handling Features:**

- **try/catch blocks**: Familiar syntax from synchronous code
- **Centralized error handling**: Single catch block for multiple operations
- **Multiple await statements**: Handle errors from any awaited operation
- **Clean error handling**: More readable than promise chains
- **Error propagation**: Errors bubble up naturally

```javascript
// Error handling with async/await
async function processUserData(userId) {
    try {
        const user = await fetchUser(userId);
        const posts = await fetchUserPosts(user.id);
        const comments = await fetchUserComments(user.id);

        return {
            user,
            posts,
            comments,
            totalPosts: posts.length,
            totalComments: comments.length
        };
    } catch (error) {
        console.error('Error processing user data:', error);
        throw new Error(`Failed to process user ${userId}: ${error.message}`);
    }
}

// Usage with error handling
processUserData(123)
    .then(data => {
        console.log('User data processed:', data);
    })
    .catch(error => {
        console.error('Processing failed:', error.message);
    });

// Multiple error handling scenarios
async function complexOperation() {
    try {
        // Step 1: Authentication
        const authResult = await authenticateUser();
        if (!authResult.success) {
            throw new Error('Authentication failed');
        }

        // Step 2: Get permissions
        const permissions = await getUserPermissions(authResult.user.id);
        if (!permissions.includes('read')) {
            throw new Error('Insufficient permissions');
        }

        // Step 3: Fetch data
        const data = await fetchUserData(authResult.user.id, permissions);

        // Step 4: Process data
        const processedData = await processData(data);

        return processedData;
    } catch (error) {
        // Handle different types of errors
        if (error.message === 'Authentication failed') {
            console.error('Please log in again');
            redirectToLogin();
        } else if (error.message === 'Insufficient permissions') {
            console.error('You do not have permission to access this data');
            showPermissionError();
        } else {
            console.error('An unexpected error occurred:', error);
            showGenericError();
        }
        throw error; // Re-throw if needed
    }
}

// Error handling with specific error types
async function handleApiCall() {
    try {
        const response = await fetch('/api/data');

        if (!response.ok) {
            if (response.status === 404) {
                throw new Error('Data not found');
            } else if (response.status === 403) {
                throw new Error('Access denied');
            } else {
                throw new Error(`HTTP error: ${response.status}`);
            }
        }

        const data = await response.json();
        return data;
    } catch (error) {
        if (error.name === 'TypeError') {
            console.error('Network error:', error.message);
        } else {
            console.error('API error:', error.message);
        }
        throw error;
    }
}
```

Try/catch blocks provide a clean and familiar way to handle errors in asynchronous code.

> **Important:** `try/catch` catches an async error only if you `await` the promise inside `try`. `try { fetchUser(1); } catch {}` (without `await`) catches nothing — the rejection happens later and becomes an *unhandled rejection*. In Node.js 15+ an unhandled rejection crashes the process, so every promise must end with `await` inside `try/catch` or with `.catch()`.

## Async/Await with Loops

Handle multiple asynchronous operations in loops with async/await, choosing between sequential and parallel processing based on your requirements.

**Processing Strategies:**

- **Sequential processing**: await in loop (one after another)
- **Parallel processing**: Promise.all() (all at once)
- **Choose based on requirements**: Dependencies vs performance
- **Sequential for dependencies**: When operations depend on each other
- **Parallel for performance**: When operations are independent

```javascript
// Sequential processing (one after another)
async function processSequentially(items) {
    const results = [];
    for (const item of items) {
        const result = await processItem(item);
        results.push(result);
    }
    return results;
}

// Parallel processing (all at once)
async function processInParallel(items) {
    const promises = items.map(item => processItem(item));
    return await Promise.all(promises);
}

// Mixed approach - batch processing
async function processInBatches(items, batchSize = 5) {
    const results = [];

    for (let i = 0; i < items.length; i += batchSize) {
        const batch = items.slice(i, i + batchSize);
        const batchResults = await Promise.all(
            batch.map(item => processItem(item))
        );
        results.push(...batchResults);
    }

    return results;
}

// Real-world example: Processing user data
async function processUsers(users) {
    const results = [];

    for (const user of users) {
        try {
            // Sequential: one request at a time. These three requests don't
            // depend on each other, so Promise.all() would be faster here.
            const profile = await fetchUserProfile(user.id);
            const posts = await fetchUserPosts(user.id);
            const comments = await fetchUserComments(user.id);

            results.push({
                user,
                profile,
                posts,
                comments,
                totalActivity: posts.length + comments.length
            });
        } catch (error) {
            console.error(`Failed to process user ${user.id}:`, error);
            results.push({
                user,
                error: error.message
            });
        }
    }

    return results;
}

// Parallel processing for independent operations
async function loadDashboardData() {
    try {
        const [users, posts, comments, notifications] = await Promise.all([
            fetchUsers(),
            fetchPosts(),
            fetchComments(),
            fetchNotifications()
        ]);

        return {
            users,
            posts,
            comments,
            notifications,
            lastUpdated: new Date()
        };
    } catch (error) {
        console.error('Failed to load dashboard data:', error);
        throw error;
    }
}

// Conditional processing
async function processItems(items, options = {}) {
    const { parallel = false, batchSize = 10 } = options;

    if (parallel) {
        return await processInParallel(items);
    } else if (batchSize > 1) {
        return await processInBatches(items, batchSize);
    } else {
        return await processSequentially(items);
    }
}
```

Choose the right processing strategy based on your specific requirements and constraints.

> **Trap: `forEach` does not wait for `async` callbacks.** `forEach` ignores the promises returned by the callback, so the code after it runs immediately. Use `for...of` (sequential) or `Promise.all` + `map` (parallel):

```javascript
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

async function double(n) {
    await delay(100);
    return n * 2;
}

async function wrong() {
    const results = [];
    [1, 2, 3].forEach(async (n) => {
        results.push(await double(n));
    });
    console.log("forEach:", results); // forEach: []  ← forEach did not wait!
}

async function right() {
    const results = [];
    for (const n of [1, 2, 3]) {
        results.push(await double(n)); // one by one, ~300 ms
    }
    console.log("for...of:", results); // for...of: [2, 4, 6]

    const parallel = await Promise.all([1, 2, 3].map(n => double(n))); // together, ~100 ms
    console.log("Promise.all + map:", parallel); // Promise.all + map: [2, 4, 6]
}

wrong().then(right);
```

## When to Use What?

Choose the right asynchronous pattern for your specific use case. Each approach has its strengths and is better suited for different scenarios.

**Pattern Selection Guide:**

- **Callbacks**: Simple operations, event handlers, legacy code
- **Promises**: Single async operations, chaining, better error handling
- **Async/await**: Complex logic, error handling, readable code
- **Promise.all()**: Parallel operations, waiting for all results
- **Promise.race()**: Timeouts, first result wins
- **Promise.allSettled()**: Partial success scenarios
- **Promise.any()**: First successful result from several sources

```javascript
// Use callbacks for simple operations and event handlers
button.addEventListener('click', handleClick);
setTimeout(() => console.log('Delayed'), 1000);

// Use promises for single operations and chaining
fetch('/api/data')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));

// Use async/await for complex logic
async function complexOperation() {
    try {
        const user = await authenticateUser();
        const permissions = await getUserPermissions(user.id);
        const data = await fetchUserData(user.id, permissions);
        return processData(data);
    } catch (error) {
        handleError(error);
    }
}

// Top-level await below works in ES modules / DevTools console (see above)
// Use Promise.all() for parallel operations
const [users, posts, comments] = await Promise.all([
    fetchUsers(),
    fetchPosts(),
    fetchComments()
]);

// Use Promise.race() for timeouts
const timeoutPromise = new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), 5000)
);

const dataPromise = fetch('/api/slow-data').then(r => r.json());

const result = await Promise.race([dataPromise, timeoutPromise]);

// Use Promise.allSettled() for partial success
const results = await Promise.allSettled([
    fetchData1(),
    fetchData2(),
    fetchData3()
]);

const successful = results
    .filter(r => r.status === 'fulfilled')
    .map(r => r.value);
```

Understanding when to use each pattern makes you a more effective JavaScript developer.

## Common Beginner Mistakes

- **Forgetting `await`:** `const user = fetchUser(1); console.log(user.name);` → `user` is a `Promise`, `user.name` is `undefined`. Write `const user = await fetchUser(1);`.
- **Not handling rejections:** a promise without `.catch()` or `try/catch` around `await` → "unhandled rejection", which stops a Node.js app.
- **`await` inside `forEach`:** `forEach` doesn't wait. Use `for...of` or `Promise.all(items.map(...))`.
- **Unnecessary sequential `await`s:** `const a = await getA(); const b = await getB();` takes the sum of both times if they're independent; `const [a, b] = await Promise.all([getA(), getB()]);` takes the longest one.
- **Forgetting `return` in `.then()`:** `.then(r => { r.json(); })` passes `undefined` to the next `.then()`; write `.then(r => r.json())`.
- **Expecting `setTimeout(fn, 0)` to run immediately:** it runs after the current code and all promise callbacks (see the event loop section).

## Summary

Mastering asynchronous programming is essential for modern JavaScript development. You've learned the three main approaches to handling asynchronous operations, each with its place in modern web development.

**Key Concepts Covered:**

- Callbacks are the foundation of async programming and are used everywhere
- Promises provide cleaner error handling and chaining capabilities
- Async/await offers the most readable and maintainable syntax
- Choose the right tool for the job based on your specific needs
- Practice with real-world examples to build proficiency

**Key Takeaways:**

- Start with callbacks to understand the basics of asynchronous programming
- Use promises for better error handling and method chaining
- Prefer async/await for complex operations and better readability
- Combine patterns as needed for optimal solutions
- Always handle errors appropriately in your asynchronous code

These concepts form the foundation for building responsive, efficient web applications that can handle complex asynchronous operations gracefully.

## Practical Exercises

### Exercise 1: Simple Promise

Create a simple Promise that resolves after 2 seconds and displays a message.

- **Solution**

```javascript
// Create a simple promise
let myPromise = new Promise((resolve) => {
    setTimeout(() => {
        resolve("Hello from Promise!");
    }, 2000);
});

// Use the promise
myPromise.then(message => {
    console.log(message);
});
// After 2 seconds: Hello from Promise!
```

### Exercise 2: Promise with Error Handling

Create a Promise that can either resolve or reject based on a condition.

- **Solution**

```javascript
// Create a promise with error handling
function checkNumber(number) {
    return new Promise((resolve, reject) => {
        if (number > 0) {
            resolve("Number is positive");
        } else {
            reject(new Error("Number is not positive")); // reject with an Error object, not a string
        }
    });
}

// Use the promise
checkNumber(5)
    .then(message => console.log(message))
    .catch(error => console.log(error.message));
// Number is positive

checkNumber(-3)
    .then(message => console.log(message))
    .catch(error => console.log(error.message));
// Number is not positive
```

### Exercise 3: Simple Async Function

Create an async function that waits for 1 second and returns a message.

- **Solution**

```javascript
// Create an async function
async function sayHello() {
    await new Promise(resolve => setTimeout(resolve, 1000));
    return "Hello after 1 second!";
}

// Use the async function
sayHello().then(message => {
    console.log(message);
});
// After 1 second: Hello after 1 second!
```

### Exercise 4: Fetch Data with Async/Await

Create an async function that simulates fetching data from an API.

- **Solution**

```javascript
// Simulate API call
async function fetchUserData() {
    // Simulate API delay
    await new Promise(resolve => setTimeout(resolve, 1500));

    // Return mock data
    return {
        name: "John Doe",
        age: 30,
        email: "john@example.com"
    };
}

// Use the function
async function displayUser() {
    try {
        const user = await fetchUserData();
        console.log("User data:", user);
    } catch (error) {
        console.log("Error:", error);
    }
}

displayUser();
// After 1.5 seconds: User data: { name: "John Doe", age: 30, email: "john@example.com" }
```

### Exercise 5: Multiple Async Operations

Create two async functions and call them both, then display the results.

- **Solution**

```javascript
// First async function
async function getFirstName() {
    await new Promise(resolve => setTimeout(resolve, 1000));
    return "Alice";
}

// Second async function
async function getLastName() {
    await new Promise(resolve => setTimeout(resolve, 800));
    return "Smith";
}

// Call both functions
async function getFullName() {
    const firstName = await getFirstName();
    const lastName = await getLastName();
    return `${firstName} ${lastName}`;
}

// Use the function
getFullName().then(fullName => {
    console.log("Full name:", fullName);
});
// After ~1.8 seconds (1000 + 800 ms, one after another): Full name: Alice Smith

// Faster: the two calls are independent, so run them in parallel (~1 second)
async function getFullNameParallel() {
    const [firstName, lastName] = await Promise.all([getFirstName(), getLastName()]);
    return `${firstName} ${lastName}`;
}

getFullNameParallel().then(fullName => console.log("Parallel:", fullName));
// After ~1 second: Parallel: Alice Smith
```

---

## Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

### Quiz 4: Asynchronous JavaScript

#### 1. Which statements about promises and async/await are correct?

- [ ] A try/catch around a promise-returning call without await will not catch its later rejection
- [ ] await blocks the entire program until the promise settles
- [ ] After a promise is fulfilled or rejected, its state and value can no longer change
- [ ] The .finally() callback receives the resolved value as its argument
- [ ] Promise.allSettled() never rejects; it reports the status of every promise

#### 2. What will this code print?

```javascript
const p = new Promise((resolve, reject) => {
  resolve("first");
  resolve("second");
  reject(new Error("oops"));
});
p.then(v => console.log(v)).catch(e => console.log(e.message));
```

- [ ] first, then oops
- [ ] second
- [ ] oops
- [ ] first

#### 3. In what order will the letters be printed?

```javascript
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
```

- [ ] A C D B
- [ ] A B C D
- [ ] A D C B
- [ ] A D B C

#### 4. `getA()` and `getB()` return independent promises. Which snippets run both operations in parallel (both started before waiting)?

- [ ]
  ```javascript
  const a = await getA();
  const b = await getB();
  ```
- [ ] `const results = await Promise.allSettled([getA(), getB()]);`
- [ ] `const [a, b] = await Promise.all([getA(), getB()]);`
- [ ] `for (const fn of [getA, getB]) { await fn(); }`

#### 5. What does this code print?

```javascript
async function getNumber() {
  return 5;
}
console.log(getNumber());
```

- [ ] undefined
- [ ] A SyntaxError, because there is no await inside the function
- [ ] A Promise object that is fulfilled with 5 (e.g. Promise { 5 })
- [ ] 5

#### 6. What does this function print (`double()` is an async function that waits 100 ms and returns `n * 2`)?

```javascript
async function run() {
  const out = [];
  [1, 2, 3].forEach(async n => {
    out.push(await double(n));
  });
  console.log(out);
}
```

- [ ] [Promise, Promise, Promise]
- [ ] []
- [ ] undefined
- [ ] [2, 4, 6]

#### 7. Given helpers: `ok(ms, v)` resolves with `v` after `ms` milliseconds, `fail(ms, msg)` rejects after `ms` milliseconds. What happens with:

```javascript
Promise.race([fail(100, "err"), ok(300, "B")])
Promise.any([fail(100, "err"), ok(300, "B")])
```

- [ ] race rejects with "err"; any fulfills with "B"
- [ ] Both fulfill with "B"
- [ ] Both reject with "err"
- [ ] race fulfills with "B"; any rejects with an AggregateError