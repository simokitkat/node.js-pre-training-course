# Lesson 3. JavaScript Objects & Arrays: Objects, Destructuring, Array and Array Methods

## Summary

Objects and arrays are the fundamental data structures in JavaScript, forming the backbone of most applications. Objects allow you to group related data and functionality together, while arrays provide ordered collections of values. This article covers everything you need to know about working with these essential data structures, from basic creation to advanced manipulation techniques.

## Plan

* What are Objects?
* Creating Objects
* Accessing Object Properties
* Modifying Objects
* Copying Objects: Reference, Shallow and Deep Copy
* Object Destructuring
* Array Destructuring
* What are Arrays?
* Creating Arrays
* Accessing Array Elements
* Array Methods - Adding Elements
* Array Methods - Removing Elements
* Array Methods - Searching
* Array Methods - Transformation
* Array Methods - Sorting and Non-Mutating Copies
* Method Chaining
* Common Beginner Mistakes
* Summary
* Practical Exercises
* Self-check Quiz

## Introduction

Objects and arrays are the fundamental data structures in JavaScript, forming the backbone of most applications. Objects allow you to group related data and functionality together, while arrays provide ordered collections of values. This article covers everything you need to know about working with these essential data structures, from basic creation to advanced manipulation techniques.

> **In simple words:** an **object** is like a passport — a set of labelled fields (`name`, `age`, `city`), where you look things up by label. An **array** is like a queue or a numbered list — items stand in order, and you find them by their position number (starting from 0).

### What are Objects?

Objects are collections of key-value pairs that allow you to group related data and functionality together. They are the foundation of JavaScript programming and provide a flexible way to structure and organize information.

**Key Characteristics:**

* **Key-value pairs** store data in the format `name: "John", age: 25` where each key is paired with a corresponding value
* **Properties** are data stored in objects that can be accessed and modified throughout the object's lifecycle
* **Methods** are functions stored in objects that provide behavior and functionality to the object
* **Flexible structure** allows you to add or remove properties dynamically, making objects adaptable to changing requirements
* **Reference type** means objects are stored by reference rather than value: a variable holds a "link" to the object, not the object itself, so multiple variables can reference the same object

Objects are particularly useful for representing real-world entities, configuration settings, and complex data structures. They provide a natural way to model relationships between different pieces of information.

```javascript
// Basic object example
let person = {
    name: "Alice",
    age: 30,
    city: "New York",
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

console.log(person.name); // "Alice"
console.log(person.greet()); // "Hello, I'm Alice"
```

### Creating Objects

There are several ways to create objects in JavaScript, each with its own advantages and use cases. Understanding these different approaches helps you choose the most appropriate method for your specific needs.

**Object Creation Methods:**

* **Object literal** uses the syntax `{ key: value }` and is the most common and concise way to create objects
* **Object constructor** uses `new Object()` syntax but is less common and more verbose than object literals
* **Object.create()** creates objects with a specific prototype (the object they inherit properties from), allowing for more control over inheritance
* **Factory functions** are functions that return objects, providing a reusable way to create similar objects

```javascript
// Object literal (most common)
let person = {
    name: "Alice",
    age: 30,
    city: "New York"
};

// Object constructor
let car = new Object();
car.brand = "Toyota";
car.year = 2020;
car.model = "Camry";

// Object.create() with null prototype (a "bare" object without inherited methods like toString)
let animal = Object.create(null);
animal.type = "dog";
animal.breed = "Golden Retriever";

// Factory function
function createUser(name, email, role = "user") {
    return {
        name: name,
        email: email,
        role: role,
        login: function() {
            console.log(`${name} logged in`);
        },
        getInfo: function() {
            return `${this.name} (${this.email}) - ${this.role}`;
        }
    };
}

let user = createUser("Bob", "bob@example.com", "admin");
console.log(user.getInfo()); // "Bob (bob@example.com) - admin"
```

The object literal syntax is preferred for most use cases due to its simplicity and readability. Factory functions are useful when you need to create multiple similar objects with consistent structure.

### Accessing Object Properties

You can access object properties using dot notation or bracket notation. Both methods work, but each has its advantages depending on the situation.

**Access Methods:**

* **Dot notation** uses `object.property` syntax and is cleaner for accessing known properties with static names
* **Bracket notation** uses `object["property"]` syntax and is more flexible for dynamic access with variable property names
* **Dynamic access** allows you to use variables for property names, enabling runtime property selection
* **Nested access** uses `object.property.subproperty` syntax to access properties within nested objects

```javascript
let person = {
    name: "Bob",
    age: 25,
    address: {
        street: "123 Main St",
        city: "Boston",
        coordinates: {
            lat: 42.3601,
            lng: -71.0589
        }
    },
    hobbies: ["reading", "gaming", "cooking"]
};

// Dot notation
console.log(person.name); // "Bob"
console.log(person.age); // 25
console.log(person.address.street); // "123 Main St"

// Bracket notation
console.log(person["name"]); // "Bob"
console.log(person["age"]); // 25
console.log(person["address"]["city"]); // "Boston"

// Dynamic access
let property = "age";
console.log(person[property]); // 25

// Nested access with both notations
console.log(person.address.coordinates.lat); // 42.3601
console.log(person["address"]["coordinates"]["lng"]); // -71.0589

// Array access within object
console.log(person.hobbies[0]); // "reading"

// Missing properties return undefined (no error)
console.log(person.email); // undefined
// ...but reading a property OF undefined throws:
// console.log(person.job.title); // TypeError: Cannot read properties of undefined (reading 'title')
// Optional chaining ?. stops and returns undefined instead:
console.log(person.job?.title); // undefined

// Getting all keys, values or key-value pairs
console.log(Object.keys(person));   // ["name", "age", "address", "hobbies"]
console.log(Object.values({ a: 1, b: 2 }));  // [1, 2]
for (const [key, value] of Object.entries({ a: 1, b: 2 })) {
    console.log(`${key}: ${value}`); // "a: 1", then "b: 2"
}
```

Bracket notation is essential when working with dynamic property names or when property names contain special characters or spaces.

### Modifying Objects

Objects are mutable, meaning you can change their properties after creation. This flexibility is powerful but requires careful management to avoid unintended side effects.

**Modification Operations:**

* **Add properties** using `object.newProp = value` syntax to dynamically add new properties to existing objects
* **Modify properties** using `object.existingProp = newValue` syntax to change the values of existing properties
* **Delete properties** using `delete object.property` syntax to remove properties from objects
* **Objects are mutable by default** (*mutable* = can be changed after creation), even when stored in a `const` variable

```javascript
let person = {
    name: "Alice",
    age: 30
};

// Add new properties
person.city = "Seattle";
person.email = "alice@example.com";
person.isActive = true;

// Modify existing properties
person.age = 31;
person.name = "Alice Johnson";

// Add nested objects
person.address = {
    street: "456 Oak Ave",
    city: "Seattle",
    zipCode: "98101"
};

// Modify nested properties
person.address.city = "Bellevue";

// Add methods
person.greet = function() {
    return `Hello, I'm ${this.name}`;
};

// Delete properties
delete person.email;
delete person.isActive;

console.log(person);
// {
//   name: "Alice Johnson",
//   age: 31,
//   city: "Seattle",
//   address: { street: "456 Oak Ave", city: "Bellevue", zipCode: "98101" },
//   greet: [Function (anonymous)]
// }
```

Understanding object mutation is crucial for writing predictable code and avoiding bugs related to shared references.

### Copying Objects: Reference, Shallow and Deep Copy

Because objects are stored by reference, `let copy = original` does **not** copy anything — both variables point to the same object. To get a real copy:

* **Shallow copy** — `{ ...obj }` (spread) or `Object.assign({}, obj)` for objects, `[...arr]` or `arr.slice()` for arrays. Only the top level is copied; nested objects are still shared.
* **Deep copy** — `structuredClone(obj)` (built into modern browsers and Node.js 17+) copies all levels. (Note: it cannot copy functions.)

```javascript
const original = { name: "Alice", address: { city: "Paris" }, tags: ["admin"] };

const reference = original;              // same object, no copy
const shallow = { ...original };         // copies only the top level
const deep = structuredClone(original);  // copies everything

shallow.name = "Bob";                    // safe: name is a top-level primitive
shallow.address.city = "London";         // changes the SHARED nested object!
deep.tags.push("editor");                // affects only the deep copy

console.log(original.name);         // "Alice"
console.log(original.address.city); // "London"  ← changed through the shallow copy
console.log(original.tags);         // ["admin"]
console.log(deep.address.city);     // "Paris"
console.log(reference === original); // true  (=== compares references)
console.log({ a: 1 } === { a: 1 });  // false (two different objects)
```

### Object Destructuring

Destructuring allows you to extract values from objects into variables using a concise syntax. This modern feature makes code cleaner and more readable by eliminating repetitive property access.

**Destructuring Features:**

* Extract multiple properties at once
* Use different variable names
* Provide default values
* Extract nested properties
* Use rest operator for remaining properties

Note: in the example below each `let` declares *new* variable names — you can't declare the same name twice with `let` in one scope (`SyntaxError: Identifier 'name' has already been declared`).

```javascript
let person = {
    name: "Charlie",
    age: 28,
    city: "Chicago",
    country: "USA",
    address: {
        street: "789 Pine St",
        zipCode: "60601"
    }
};

// Basic destructuring
let { name, age } = person;
console.log(name); // "Charlie"
console.log(age); // 28

// Different variable names
let { name: fullName, age: years } = person;
console.log(fullName); // "Charlie"
console.log(years); // 28

// Default values (used only if the property is missing/undefined)
let { country, status = "active" } = person;
console.log(country); // "USA"
console.log(status); // "active"

// Nested destructuring
let { address: { street, zipCode } } = person;
console.log(street); // "789 Pine St"
console.log(zipCode); // "60601"

// Rest operator (collects the remaining properties into a new object)
let { address, ...otherInfo } = person;
console.log(otherInfo); // { name: "Charlie", age: 28, city: "Chicago", country: "USA" }

// Destructuring in function parameters
function greetUser({ name, age, city = "Unknown" }) {
    return `Hello ${name}, age ${age} from ${city}`;
}

console.log(greetUser(person)); // "Hello Charlie, age 28 from Chicago"
```

Destructuring is particularly useful when working with function parameters, API responses, and configuration objects.

### Array Destructuring

Array destructuring extracts values from arrays based on their position. Since arrays are ordered collections, destructuring works by position rather than property names.

**Array Destructuring Features:**

* Extract by position
* Skip elements with commas
* Use rest operator for remaining elements
* Swap variables easily
* Default values for missing elements

```javascript
let colors = ["red", "green", "blue", "yellow", "purple"];

// Basic destructuring
let [first, second, third] = colors;
console.log(first); // "red"
console.log(second); // "green"
console.log(third); // "blue"

// Skip elements
let [primary, , tertiary] = colors;
console.log(primary); // "red"
console.log(tertiary); // "blue"

// Rest operator
let [firstColor, ...otherColors] = colors;
console.log(firstColor); // "red"
console.log(otherColors); // ["green", "blue", "yellow", "purple"]

// Default values
let [a, b, c, d, e, f = "default"] = colors;
console.log(f); // "default"

// Swap variables
let x = 1, y = 2;
[x, y] = [y, x];
console.log(x); // 2
console.log(y); // 1

// Destructuring function returns
function getCoordinates() {
    return [40.7128, -74.0060];
}

let [latitude, longitude] = getCoordinates();
console.log(latitude); // 40.7128
console.log(longitude); // -74.006 (trailing zeros are not printed)

// Nested array destructuring
let matrix = [[1, 2], [3, 4], [5, 6]];
let [[m1, m2], [m3, m4]] = matrix;
console.log(m1, m2, m3, m4); // 1 2 3 4
```

Array destructuring is particularly useful for working with function returns, API responses, and when you need to extract specific elements from arrays.

### What are Arrays?

Arrays are ordered collections of values that allow you to store multiple items in a single variable. They are one of the most important data structures in JavaScript and provide powerful methods for data manipulation.

**Array Characteristics:**

* **Ordered collection** means elements have specific positions that determine their order in the array
* **Zero-based indexing** means the first element is at index 0, with subsequent elements at increasing indices
* **Can contain any data type** including numbers, strings, objects, and other arrays, making arrays very flexible
* **Dynamic size**: Can grow and shrink as needed
* **Reference type**: Stored by reference, not value

Arrays are essential for storing lists of data, implementing algorithms, and working with collections of related information.

```javascript
// Array with different data types
let mixedArray = [
    "string",
    42,
    true,
    { name: "object" },
    [1, 2, 3],
    function() { return "function"; }
];

console.log(mixedArray[0]); // "string"
console.log(mixedArray[3].name); // "object"
console.log(mixedArray[5]()); // "function"
```

### Creating Arrays

There are several ways to create arrays in JavaScript, each with its own advantages and use cases. Understanding these different approaches helps you choose the most appropriate method.

**Array Creation Methods:**

* **Array literal**: `[item1, item2, item3]` - Most common and concise
* **Array constructor**: `new Array()` - Less common, can be confusing
* **Array.of()**: Create from individual arguments
* **Array.from()**: Create from *iterables* (things you can loop over: strings, arrays, Sets) or array-like objects (`{ length: 5 }`)

```javascript
// Array literal (most common)
let fruits = ["apple", "banana", "orange"];
let numbers = [1, 2, 3, 4, 5];
let empty = [];

// Array constructor
let colors = new Array("red", "green", "blue");
let sized = new Array(3); // Creates array with 3 empty slots
console.log(sized); // [ <3 empty items> ] in Node.js, [empty × 3] in Chrome

// Array.of() - creates array from arguments
let digits = Array.of(1, 2, 3); // [1, 2, 3]
let single = Array.of(7); // [7] (not array with 7 empty slots)

// Array.from() - create from iterable
let chars = Array.from("hello"); // ["h", "e", "l", "l", "o"]
let squares = Array.from([1, 2, 3], x => x * x); // [1, 4, 9]
let range = Array.from({ length: 5 }, (_, i) => i + 1); // [1, 2, 3, 4, 5]

// Mixed data types
let mixed = ["string", 42, true, { name: "test" }, [1, 2, 3]];
```

The array literal syntax is preferred for most use cases due to its simplicity and clarity. `Array.from()` is particularly useful for creating arrays from other data structures.

### Accessing Array Elements

Array elements are accessed using their index position with bracket notation. Understanding array indexing is crucial for effective array manipulation.

**Access Methods:**

* **Zero-based indexing**: First element is at index 0
* **Bracket notation**: `array[index]`
* **Last element**: `array[array.length - 1]`, or `array.at(-1)` (`at()` supports negative indexes; plain `array[-1]` does **not** work)
* **Out of bounds**: Returns `undefined`

```javascript
let fruits = ["apple", "banana", "orange", "grape", "kiwi"];

// Access by index
console.log(fruits[0]); // "apple"
console.log(fruits[1]); // "banana"
console.log(fruits[2]); // "orange"

// Last element
console.log(fruits[fruits.length - 1]); // "kiwi"
console.log(fruits.at(-1)); // "kiwi"

// Out of bounds
console.log(fruits[10]); // undefined
console.log(fruits[-1]); // undefined

// Modify elements
fruits[1] = "mango";
console.log(fruits); // ["apple", "mango", "orange", "grape", "kiwi"]

// Check if element exists
if (fruits[2] !== undefined) {
    console.log("Element exists");
}

// Access nested arrays
let matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]];
console.log(matrix[1][2]); // 6

// Dynamic access
let index = 2;
console.log(fruits[index]); // "orange"

// Looping over all elements with for...of
for (const fruit of fruits) {
    console.log(fruit); // "apple", "mango", "orange", "grape", "kiwi"
}
```

Array indexing is straightforward but requires attention to bounds checking to avoid accessing undefined elements.

### Array Methods - Adding Elements

Array methods provide powerful ways to modify arrays. `push`, `unshift` and `splice` *mutate* (change) the original array; `push` and `unshift` return the new length, `splice` returns an array of removed elements. `concat` and spread `[...a, ...b]` create a new array instead.

**Adding Methods:**

* **push()**: Add elements to the end
* **unshift()**: Add elements to the beginning
* **splice()**: Add/remove elements at any position
* **concat()**: Combine arrays (doesn't modify original)

```javascript
let fruits = ["apple", "banana"];

// Add to end
fruits.push("orange");
console.log(fruits); // ["apple", "banana", "orange"]

// Add multiple elements to end
fruits.push("grape", "kiwi");
console.log(fruits); // ["apple", "banana", "orange", "grape", "kiwi"]

// Add to beginning
fruits.unshift("mango");
console.log(fruits); // ["mango", "apple", "banana", "orange", "grape", "kiwi"]

// Add at specific position (splice)
fruits.splice(2, 0, "pineapple"); // Insert at index 2, remove 0 elements
console.log(fruits); // ["mango", "apple", "pineapple", "banana", "orange", "grape", "kiwi"]

// Add multiple elements at specific position
fruits.splice(3, 0, "cherry", "strawberry");
console.log(fruits); // ["mango", "apple", "pineapple", "cherry", "strawberry", "banana", "orange", "grape", "kiwi"]

// Combine arrays (doesn't modify original)
let moreFruits = ["peach", "plum"];
let allFruits = fruits.concat(moreFruits);
console.log(allFruits); // Combined array
console.log(fruits); // Original array unchanged

// Using spread operator for concatenation
let combined = [...fruits, ...moreFruits];
console.log(combined); // Same result as concat
```

Understanding these methods helps you manipulate arrays effectively while being aware of which methods modify the original array.

### Array Methods - Removing Elements

You can remove elements from arrays using various methods, each with different behavior and use cases.

**Removing Methods:**

* **pop()**: Remove and return last element
* **shift()**: Remove and return first element
* **splice()**: Remove elements from any position
* **slice()**: Extract elements without modifying original

```javascript
let fruits = ["apple", "banana", "orange", "grape", "kiwi"];

// Remove from end
let lastFruit = fruits.pop();
console.log(lastFruit); // "kiwi"
console.log(fruits); // ["apple", "banana", "orange", "grape"]

// Remove from beginning
let firstFruit = fruits.shift();
console.log(firstFruit); // "apple"
console.log(fruits); // ["banana", "orange", "grape"]

// Remove from specific position
let removed = fruits.splice(1, 1); // Remove 1 element at index 1
console.log(removed); // ["orange"]
console.log(fruits); // ["banana", "grape"]

// Remove multiple elements
fruits = ["apple", "banana", "orange", "grape", "kiwi"];
let removedMultiple = fruits.splice(1, 3); // Remove 3 elements starting at index 1
console.log(removedMultiple); // ["banana", "orange", "grape"]
console.log(fruits); // ["apple", "kiwi"]

// Extract without modifying original
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
let extracted = numbers.slice(2, 6); // Extract from index 2 to 5 (exclusive)
console.log(extracted); // [3, 4, 5, 6]
console.log(numbers); // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] (unchanged)

// Extract from beginning
let firstThree = numbers.slice(0, 3);
console.log(firstThree); // [1, 2, 3]

// Extract from end
let lastThree = numbers.slice(-3);
console.log(lastThree); // [8, 9, 10]
```

These methods provide flexible ways to remove elements while understanding which operations modify the original array.

### Array Methods - Searching

Array methods help you find elements and check conditions within arrays. These methods are essential for data processing and validation.

**Searching Methods:**

* **indexOf()**: Find element index
* **includes()**: Check if element exists
* **find()**: Find first element meeting condition
* **findIndex()**: Find index of first element meeting condition
* **some()**: Check if any element meets condition
* **every()**: Check if all elements meet condition

```javascript
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
let users = [
    { name: "Alice", age: 25, city: "New York" },
    { name: "Bob", age: 30, city: "Boston" },
    { name: "Charlie", age: 35, city: "New York" },
    { name: "Diana", age: 28, city: "Chicago" }
];

// Find index
console.log(numbers.indexOf(5)); // 4
console.log(numbers.indexOf(15)); // -1 (not found)
console.log(numbers.lastIndexOf(5)); // 4 (if multiple occurrences)

// Check existence
console.log(numbers.includes(7)); // true
console.log(numbers.includes(15)); // false

// Find first element meeting condition
let firstEven = numbers.find(num => num % 2 === 0);
console.log(firstEven); // 2

let firstAdult = users.find(user => user.age >= 30);
console.log(firstAdult); // { name: "Bob", age: 30, city: "Boston" }

// Find index of first element meeting condition
let firstEvenIndex = numbers.findIndex(num => num % 2 === 0);
console.log(firstEvenIndex); // 1

let adultIndex = users.findIndex(user => user.age >= 30);
console.log(adultIndex); // 1

// Check if any element meets condition
let hasLargeNumber = numbers.some(num => num > 8);
console.log(hasLargeNumber); // true

let hasNewYorkUser = users.some(user => user.city === "New York");
console.log(hasNewYorkUser); // true

// Check if all elements meet condition
let allPositive = numbers.every(num => num > 0);
console.log(allPositive); // true

let allAdults = users.every(user => user.age >= 18);
console.log(allAdults); // true

let allFromNewYork = users.every(user => user.city === "New York");
console.log(allFromNewYork); // false
```

These searching methods are powerful tools for data validation and finding specific elements in arrays.

### Array Methods - Transformation

Transformation methods create new arrays from existing ones without modifying the original array. These methods are essential for functional programming and data processing.

**Transformation Methods:**

* **map()**: Transform each element
* **filter()**: Select elements meeting condition
* **reduce()**: Combine elements into single value
* **flat()**: Flatten nested arrays
* **flatMap()**: Map and flatten in one operation

```javascript
let numbers = [1, 2, 3, 4, 5];
let users = [
    { name: "Alice", age: 25, salary: 50000 },
    { name: "Bob", age: 30, salary: 60000 },
    { name: "Charlie", age: 35, salary: 55000 },
    { name: "Diana", age: 28, salary: 70000 }
];

// Transform each element
let doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

let names = users.map(user => user.name);
console.log(names); // ["Alice", "Bob", "Charlie", "Diana"]

let salaries = users.map(user => user.salary * 1.1); // 10% raise
console.log(salaries); // [55000.00000000001, 66000, 60500.00000000001, 77000]
// Floating point imprecision! Round when needed:
console.log(users.map(user => Math.round(user.salary * 1.1))); // [55000, 66000, 60500, 77000]

// Filter elements meeting condition
let evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4]

let adults = users.filter(user => user.age >= 30);
console.log(adults); // [{ name: "Bob", age: 30, salary: 60000 }, { name: "Charlie", age: 35, salary: 55000 }]

let highEarners = users.filter(user => user.salary > 55000);
console.log(highEarners); // [{ name: "Bob", age: 30, salary: 60000 }, { name: "Diana", age: 28, salary: 70000 }]

// Reduce to single value
let sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum); // 15

let totalSalary = users.reduce((total, user) => total + user.salary, 0);
console.log(totalSalary); // 235000

let averageAge = users.reduce((sum, user) => sum + user.age, 0) / users.length;
console.log(averageAge); // 29.5

// Flatten nested arrays
let nested = [[1, 2], [3, 4], [5, 6]];
let flattened = nested.flat();
console.log(flattened); // [1, 2, 3, 4, 5, 6]

let deeplyNested = [[1, [2, 3]], [4, [5, 6]]];
let deeplyFlattened = deeplyNested.flat(2);
console.log(deeplyFlattened); // [1, 2, 3, 4, 5, 6]

// FlatMap (map then flatten)
let sentences = ["Hello world", "JavaScript is great"];
let words = sentences.flatMap(sentence => sentence.split(" "));
console.log(words); // ["Hello", "world", "JavaScript", "is", "great"]
```

These transformation methods are powerful tools for data processing and functional programming patterns.

### Array Methods - Sorting and Non-Mutating Copies

`sort()` and `reverse()` **mutate** the original array. Also, `sort()` without arguments converts elements to strings and sorts them alphabetically — so numbers get sorted "wrong". Always pass a compare function for numbers: `(a, b) => a - b` (ascending) or `(a, b) => b - a` (descending).

Since ES2023 (Node.js 20+, modern browsers) there are non-mutating versions that return a new array: `toSorted()`, `toReversed()`, `toSpliced()` and `with(index, value)`.

```javascript
let numbers = [10, 1, 5, 100, 25];

console.log(numbers.sort());               // [1, 10, 100, 25, 5]  ← alphabetical!
console.log(numbers.sort((a, b) => a - b)); // [1, 5, 10, 25, 100]
console.log(numbers.sort((a, b) => b - a)); // [100, 25, 10, 5, 1]
console.log(numbers);                      // [100, 25, 10, 5, 1] ← original changed

let names = ["bob", "Alice", "charlie", "Dave"];
console.log(names.toSorted()); // ["Alice", "Dave", "bob", "charlie"] (uppercase first)
console.log(names.toSorted((a, b) => a.localeCompare(b))); // ["Alice", "bob", "charlie", "Dave"]

// Non-mutating versions (ES2023)
const scores = [3, 1, 2];
console.log(scores.toSorted());   // [1, 2, 3]
console.log(scores.toReversed()); // [2, 1, 3]
console.log(scores.with(0, 99));  // [99, 1, 2]
console.log(scores);              // [3, 1, 2] ← unchanged
```

### Method Chaining

Method chaining allows you to combine multiple array operations in a single, readable statement. Each method returns an array (`filter`, `map` and `slice` return a new one; `sort` returns the same, sorted array), which can be used by the next method in the chain. `reduce` usually ends the chain because it returns a single value.

**Chaining Benefits:**

* Chain multiple methods together
* Each method returns an array for the next step
* Read from left to right
* Very powerful for data processing
* More readable than nested operations

```javascript
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
let users = [
    { name: "Alice", age: 25, city: "New York", salary: 50000 },
    { name: "Bob", age: 30, city: "Boston", salary: 60000 },
    { name: "Charlie", age: 35, city: "New York", salary: 55000 },
    { name: "Diana", age: 28, city: "Chicago", salary: 70000 },
    { name: "Eve", age: 22, city: "New York", salary: 45000 }
];

// Basic chaining
let result = numbers
    .filter(num => num % 2 === 0)  // [2, 4, 6, 8, 10]
    .map(num => num * 2)           // [4, 8, 12, 16, 20]
    .reduce((sum, num) => sum + num, 0); // 60

console.log(result); // 60

// Complex data processing
let newYorkAdults = users
    .filter(user => user.city === "New York")
    .filter(user => user.age >= 25)
    .map(user => ({
        name: user.name,
        salary: user.salary,
        bonus: user.salary * 0.1
    }))
    .sort((a, b) => b.salary - a.salary);

console.log(newYorkAdults);
// [
//   { name: "Charlie", salary: 55000, bonus: 5500 },
//   { name: "Alice", salary: 50000, bonus: 5000 }
// ]
// (sorted by salary, highest first; Eve is filtered out by age)

// Statistical analysis
let stats = users
    .filter(user => user.age >= 25)
    .map(user => user.salary)
    .reduce((acc, salary) => {
        acc.total += salary;
        acc.count++;
        acc.average = acc.total / acc.count;
        return acc;
    }, { total: 0, count: 0, average: 0 });

console.log(stats); // { total: 235000, count: 4, average: 58750 } (Eve, 22, is filtered out)

// Data transformation pipeline
let processedData = users
    .filter(user => user.salary > 50000)
    .map(user => ({
        ...user,
        salary: user.salary * 1.05, // 5% raise
        category: user.salary > 60000 ? "high" : "medium"
    }))
    .sort((a, b) => b.salary - a.salary)
    .slice(0, 3); // Top 3

console.log(processedData);
// [
//   { name: "Diana", age: 28, city: "Chicago", salary: 73500, category: "high" },
//   { name: "Bob", age: 30, city: "Boston", salary: 63000, category: "medium" },
//   { name: "Charlie", age: 35, city: "New York", salary: 57750, category: "medium" }
// ]
// (category is calculated from the OLD salary: user.salary still refers to the original object)
```

Method chaining makes complex data processing operations more readable and maintainable.

### Common Beginner Mistakes

* **Thinking `=` copies an object:** `const b = a; b.x = 1;` also changes `a`. Use `{ ...a }` or `structuredClone(a)`.
* **Sorting numbers without a compare function:** `[10, 1, 5].sort()` → `[1, 10, 5]`. Use `.sort((a, b) => a - b)`.
* **Forgetting that some methods mutate:** `sort`, `reverse`, `splice`, `push`, `pop` change the original array; `toSorted`, `toReversed`, `slice`, `map`, `filter` do not.
* **Using `array[-1]` for the last element:** it returns `undefined`; use `array.at(-1)`.
* **Comparing objects/arrays with `===`:** `[1, 2] === [1, 2]` is `false` (different references). Compare their contents instead.
* **Reading a property of `undefined`:** `user.address.city` throws if `address` is missing; use `user.address?.city`.

### Summary

Objects and arrays are fundamental data structures in JavaScript that form the foundation of most applications. You've learned how to create, access, and manipulate these essential data structures using modern JavaScript features.

**Key Concepts Covered:**

* Objects store key-value pairs and provide flexible data organization
* Arrays store ordered collections and offer powerful manipulation methods
* Destructuring extracts values elegantly from both objects and arrays
* Array methods provide powerful tools for data processing
* Method chaining combines operations efficiently for complex data manipulation

**Key Takeaways:**

* Choose the right data structure for your specific needs
* Use destructuring for cleaner, more readable code
* Master array methods for effective data processing
* Chain methods together for complex operations
* Practice with real-world examples to build proficiency

These concepts form the foundation for more advanced JavaScript programming and modern web development. Master these fundamentals, and you'll be well-prepared to tackle complex applications and frameworks.

### Practical Exercises

#### Exercise 1: Create a Simple Object

Create an object that represents a person with name, age, and city properties.

* **Solution**

```javascript
// Create a person object
let person = {
    name: "Alice",
    age: 25,
    city: "New York"
};

// Display the object
console.log(person); // { name: "Alice", age: 25, city: "New York" }
console.log(`Name: ${person.name}, Age: ${person.age}, City: ${person.city}`);
// Name: Alice, Age: 25, City: New York
```

#### Exercise 2: Access Object Properties

Create an object and access its properties using both dot notation and bracket notation.

* **Solution**

```javascript
// Create a car object
let car = {
    brand: "Toyota",
    model: "Camry",
    year: 2020
};

// Access using dot notation
console.log(car.brand); // Toyota
console.log(car.model); // Camry

// Access using bracket notation
console.log(car["year"]); // 2020
console.log(car["brand"]); // Toyota
```

#### Exercise 3: Create a Simple Array

Create an array of your favorite colors and display them.

* **Solution**

```javascript
// Create an array of colors
let colors = ["red", "blue", "green", "yellow"];

// Display the array
console.log(colors); // ["red", "blue", "green", "yellow"]

// Display each color
colors.forEach(color => {
    console.log(`I like ${color}`);
});
// I like red
// I like blue
// I like green
// I like yellow
```

#### Exercise 4: Array Length and Access

Create an array of numbers and find its length, then access the first and last elements.

* **Solution**

```javascript
// Create an array of numbers
let numbers = [10, 20, 30, 40, 50];

// Get array length
console.log(`Array length: ${numbers.length}`); // Array length: 5

// Access first element
console.log(`First element: ${numbers[0]}`); // First element: 10

// Access last element
console.log(`Last element: ${numbers[numbers.length - 1]}`); // Last element: 50
```

#### Exercise 5: Add Elements to Array

Create an array and add new elements to it using push() method.

* **Solution**

```javascript
// Create an array
let fruits = ["apple", "banana"];

// Add new fruits
fruits.push("orange");
fruits.push("grape");

// Display the updated array
console.log(fruits); // ["apple", "banana", "orange", "grape"]
console.log(`Total fruits: ${fruits.length}`); // Total fruits: 4
```

### Self-check Quiz

Check yourself with the quiz that follows this lesson in the LMS. You can take it as many times as you like — use it as a trainer: after each attempt, look at the correct answers for the questions you got wrong and go back to the matching section of the lesson.

## Quiz 3: JavaScript Objects & Arrays

### 1. What will this code print?

```javascript
const { a, b = 5, ...rest } = { a: 1, c: 3, d: 4 };
console.log(a, b, rest);
```

* [ ] `1 5 { c: 3, d: 4 }`
* [ ] `1 undefined { c: 3, d: 4 }`
* [ ] `1 5 [3, 4]`
* [ ] `1 5 { a: 1, c: 3, d: 4 }`

### 2. What will this code print?

```javascript
console.log([10, 1, 5, 100].sort());
```

* [ ] `[100, 10, 5, 1]`
* [ ] `[1, 5, 10, 100]`
* [ ] `[1, 10, 100, 5]`
* [ ] `[10, 1, 5, 100]`

### 3. What will this code print?

```javascript
const total = [1, 2, 3, 4, 5, 6]
  .filter(n => n % 2 !== 0)
  .map(n => n * 10)
  .reduce((sum, n) => sum + n, 0);
console.log(total);
```

* [ ] `120`
* [ ] `90`
* [ ] `[10, 30, 50]`
* [ ] `210`

### 4. Which of these array methods change (mutate) the original array? *(Multiple choice)*

* [ ] `slice()`
* [ ] `map()`
* [ ] `sort()`
* [ ] `reverse()`
* [ ] `splice()`

### 5. What will this code print?

```javascript
const arr = [1, 2, 3, 4, 5];
const r = arr.splice(1, 2);
console.log(r, arr);
```

* [ ] `[2] [1, 3, 4, 5]`
* [ ] `[2, 3] [1, 2, 3, 4, 5]`
* [ ] `[1, 2] [3, 4, 5]`
* [ ] `[2, 3] [1, 4, 5]`

### 6. What will this code print?

```javascript
const a = { n: 1, inner: { v: 1 } };
const b = { ...a };
b.n = 2;
b.inner.v = 2;
console.log(a.n, a.inner.v);
```

* [ ] `2 2`
* [ ] `1 1`
* [ ] `2 1`
* [ ] `1 2`

### 7. Which of the following expressions evaluate to true? *(Multiple choice)*

* [ ] `const list = ["a", "b"]; list[-1] === undefined`
* [ ] `typeof [] === "array"`
* [ ] `const x = {}; const y = x; x === y`
* [ ] `Array.isArray([])`
* [ ] `[1, 2] === [1, 2]`