# 1. Introduction to JavaScript and ES6

## What is JavaScript?

- **JavaScript** is a **versatile and widely used** programming language that plays a **pivotal role** in web development.
- Allows developers to create **interactive and dynamic websites**, enhancing the **user experience**.
- Created in the **mid-1990s** and has since become a **fundamental part of web development**.
- **Executed in web browsers**, making it essential for enhancing user experience.


## What JavaScript is Known For

| Capability | Description |
|---|---|
| **Manipulating the DOM** | JavaScript can change a web page's **content, structure, and style** — like a "magic wand" for web elements. |
| **Handling events** | Responds to user interactions — button clicks, mouse movements — making websites more **engaging**. |

## How does JavaScript Work?

- When you visit a website, the browser downloads **HTML, CSS, and JavaScript** files.
- JavaScript instructs the browser on how to make the page **interactive and user-friendly**.
- Example: clicking a button can trigger JavaScript to **show a message**, **change page colors**, or **load new information** — all **without refreshing the whole page**.


## ES6 (ECMAScript 6): The Evolution of JavaScript

- JavaScript's evolution has brought several **significant updates**.
- **ES6** (also called **ECMAScript 2015**) is one of the most **transformative milestones**.
- Introduced numerous **new features**, **syntax enhancements**, and **improved functionality** — making JavaScript **more powerful and developer-friendly**.


## JavaScript in Web Development

| Use Case | Description |
|---|---|
| **Enhancing user experience** | Validates form data, creates interactive forms, provides real-time feedback. |
| **Dynamic web content** | Loads new content without refreshing the entire page — e.g., real-time social media feeds. |
| **Animations and visual effects** | Creates animations, sliders, and other visual effects to improve aesthetics. |
| **Web applications** | Apps like **Google Docs, Netflix, and Trello** rely heavily on JavaScript for a smooth, responsive experience. |


## Adding JavaScript to an HTML File

### 1. Inline JavaScript

- Include JavaScript directly in the HTML file using the `<script>` tag within the `<body>`.
- Can also be placed in the `<head>` section, but this **may lead to unexpected results**.

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Web Page</title>
</head>
<body>
    <h1>Introduction to Javascript</h1>
    <script>
        // Your JavaScript code goes here
    </script>
</body>
</html>
```

### 2. External JavaScript File

- Recommended for **larger projects** and better organization.
- Steps:
  1. **Create a separate JS file** (e.g., `script.js`) and add your JavaScript code to it.

  ```javascript
  // script.js

  // Your javascript code here
  function sayHello() {
      alert("Hello, World!");
  }
  ```

  2. In your HTML file, include a `<script>` tag with the `src` attribute pointing to the JS file — placed **just before the closing `</body>` tag** for best practice.

  ```html
  <!DOCTYPE html>
  <html>
  <head>
      <title>My Web Page</title>
  </head>
  <body>
      <h1>Introduction to Javascript</h1>
      <script src="script.js"></script>
  </body>
  </html>
  ```

- This approach keeps HTML **clean** and separates JavaScript code for **easier maintenance and reuse**.


## How to See Outputs in JavaScript?

### 1. `console.log`

- Handy for **checking values**, **debugging errors**, and seeing the **results of your code**.

```javascript
console.log("This is a debug message");
```

- To open the **developer console** in most browsers: press **F12**, or right-click anywhere on the page and select **Inspect** / **Inspect Element**, then go to the **Console** tab.

### 2. Altering the DOM

- JavaScript can **dynamically change** the content of a web page by altering the DOM — updating text, inserting elements, or modifying attributes.

```html
<body>
<p id="output"></p>

<script>
    document.getElementById("output").innerHTML = "Hello, World!";
</script>
</body>
```

- In this example, JavaScript finds the element with **ID `output`** and changes its content.

### 3. Pop-up Dialogues

JavaScript provides **three types** of dialogues:

| Dialogue | Description |
|---|---|
| `alert()` | Shows a **message** in a pop-up dialogue. |
| `confirm()` | Displays a message and prompts the user for a **yes/no response**. |
| `prompt()` | Displays a message and allows the user to **input text**. |

```javascript
// alert()
alert("This is an alert message!");

// confirm()
var result = confirm("Do you like JavaScript?");

// prompt()
var userInput = prompt("Enter your name:");
```

- Choose the method that best suits your purpose.

---

# 2. Data Types and Variables

## Variables in JavaScript

- **Variables** are used to **store and manage data**.
- Act as **containers** for various types of information or values.
- Think of a variable as a **named storage location** that holds data, usable in your JavaScript code.
- Initialization is **optional** — you can assign an initial value when declaring a variable.


## Declaring Variables

To create a variable, you must declare it using one of three keywords: `var`, `let`, or `const`. Declaration tells JavaScript to **reserve a spot in memory** to store data.

| Keyword | Introduced | Scope | Description |
|---|---|---|---|
| `var` | Original JavaScript | **Function-level scope** | Available throughout the **entire function** in which it is declared. |
| `let` | ES6 | **Block-level scope** | Available only within the **block** (enclosed by `{ }`) in which it is defined. More predictable and less error-prone. |
| `const` | ES6 | **Block-level scope** | Used for **constant values**. Once assigned, it **cannot be reassigned**. Often used for values that should not change — e.g., mathematical constants or references to immutable objects. |

```javascript
// function-scoped

function example() {
    if (true) {
        var x = 10;
    }
    console.log(x); // 10 (available outside the if block)
}
```
```javascript
// block-scoped

{
    let x = 10;
}
// console.log(x); // Error: x is not defined (outside the block)
```
```javascript
// block-scoped, constant

const pi = 3.14;
// pi = 3.14159; // Error: Assignment to a constant variable

if (true) {
    const x = 10;
}
// console.log(x); // Error: x is not defined (outside the if block)
```

## Variable Naming Rules

- Variable names **must start** with a **letter**, **underscore (`_`)**, or **dollar sign (`$`)**.
- Can contain **letters, numbers, underscores (`_`)**, and **dollar signs (`$`)**.
- Variable names are **case-sensitive**.

```javascript
let myVariable; // Valid variable name
let my_variable; // Valid variable name
let $price; // Valid variable name
let 2day; // Invalid variable name (starts with a number)
```
### Reassignment vs. Redeclaration

- `let` variables **can be reassigned**, but **not redeclared** within the same block.

```javascript
{
    let a = 9;
    a = 12;
}
```
- `const` variables can be **neither reassigned nor redeclared** within the same block.

```javascript
{
    const a = 9;
    const a = 12; // will give error
}
```

## Why Variables Matter

- Understanding variables is crucial for **managing and manipulating data** in JavaScript.
- They allow you to work with different types of information, making code **dynamic and adaptable**.


## Data Types in JavaScript

- **Data types** are classifications that specify **what kind of data** can be stored and manipulated in a program.
- JavaScript is a **dynamically typed language** — you don't need to explicitly specify a variable's data type when declaring it.
- The data type is determined **dynamically at runtime**, based on the assigned value.

JavaScript's built-in data types fall into **two major categories**:
1. **Primitive data types**
2. **Composite data types**


## Primitive Data Types

| Type | Description |
|---|---|
| **String** | Represents **text**. Enclosed in single or double quotes. |
| **Number** | Represents both **integers** and **floating-point numbers**. |
| **Boolean** | Represents `true` or `false` values. |
| **Undefined** | A variable that has been **declared**, but **hasn't been assigned a value**. |
| **Null** | Represents an **empty value** or the **absence of any object value**. |

```javascript
let name = "Alice";      // String

let age = 30;      // Number: Integer
let price = 9.99;      // Number: Floating-point

let isActive = true;      // Boolean

let x;          // Undefined

let emptyValue = null;         // Null
```


## Composite Data Types

- **Composite data types** hold and manage **multiple values as a single unit**.
- Used to **organize and manipulate collections** of data, making it easier to work with complex structures.

| Type | Description |
|---|---|
| **Array** | A **list-like** data structure for storing multiple values. |
| **Object** | A **collection of key-value pairs** used for structured data storage. |

```javascript
let my_array = [1, 2, 3, 4, 5];  // Array

var person = {                           // Object
    name: "John",
    age: 30,
    city: "New York"
};
```

## Importance of Using JavaScript
- JavaScript's **dynamic typing** allows variables to **change data types during execution**, making it a versatile language.

---

# 3. Introduction to Functions and Types of Functions

## What is a Function?

- A **function** is a **reusable block of code** that can be defined and executed **as many times as needed**.
- Functions are a **fundamental part** of JavaScript, used to **encapsulate and organize code** into manageable, reusable units.
- Essential for building **complex applications** — they improve code **structure, readability, and maintainability**.


## Declaring and Calling a Function

- Declare a function using the `function` keyword, followed by a **name**, **parentheses `()`**, and the function's code enclosed in **curly braces `{}`**.

```javascript
function sayHello() {
    console.log("Hello!");
}
```

- After declaration, **call** the function using its name followed by parentheses.
- Calling a function **executes the code** within its block.

```javascript
sayHello(); // This will print "Hello!"
```


## Categories of Functions

Functions can be categorized into **two main types**, based on their parameters/inputs:


### Non-parameterized functions

Do **not require any parameters** to operate. Perform tasks without receiving specific input values — often used for tasks that rely solely on **internal logic** or **external factors**.

```html
<body>
    <p id="functiondata1"></p>

    <script>
        function add() {
            const a = 3;
            const b = 4;
            return a + b;
        }

        document.getElementById("functiondata1").innerHTML = add();
    </script>
</body>
```

### Parameterized functions

Accept **one or more parameters** that provide input data. Parameters are defined in the function declaration. Specific values are passed when the function is called.


```html
<body>
  <p id="functiondata1"></p>

    <script>
      function add(a, b) {
        return a + b;
        }

        document.getElementById("functiondata1").innerHTML = add(3, 4);
        // Here, 3 and 4 are the arguments passed to the function as parameters.
    </script>
</body>
```

## Parameterized and Non-Parameterized Functions

- **Parameterized functions** are **versatile** — they adapt to different input values, making them more flexible.
- **Non-parameterized functions** are **simpler** and better suited for tasks that don't need external data.

## Parameters and Arguments

- **Parameters** — variables defined in the function declaration to accept input values.
- **Arguments** — the actual values passed to a function when calling it.

```javascript
function add(a, b) {   // a and b are parameters
    return a + b;
}

document.getElementById('functiondata1').innerHTML = add(3, 4);              // 3 and 4 are arguments
```


## Ways to Write a Function

There are **two ways** of writing a function in JavaScript:

### 1. Function Declaration

- The **traditional way** to define a function — similar to how functions are defined in other programming languages.
- Declared using the `function` keyword, followed by the function name and parameters.

```javascript
// function declaration
function add(a, b) {
    return a + b;
}
add(3, 4); // function calling
```

### 2. Function Expression

- Defines a function using a **variable** and stores the function in that variable.

```javascript
// Function Expression
const add = function(a, b) {
    console.log(a + b);
}

// Calling function
add(2, 3);
```


## Types of Functions

JavaScript has several types of functions:

| Type | Description |
|---|---|
| **Named function** | Has a **specific name** that can be called by that name. Typically declared using the `function` keyword and can be defined anywhere in the code. Beneficial for **debugging**, since the name appears in the **call stack**, aiding in identifying and tracking bugs. |
| **Immediately Invoked Function Expression (IIFE)** | A function that is **defined and executed immediately** after its creation. Often used to **encapsulate variables and code** within a private scope, preventing **global scope contamination** and variable conflicts. |
| **Arrow function** | A more **concise** way to write functions, introduced in **ES6**. Often used for **short, simple functions**. |
| **Anonymous function** | A function **without a name**. Often used as **arguments for other functions** or assigned to variables. Can be created using **arrow function syntax**. |

### Examples

```javascript
// Named function
function add(a, b) {
    console.log(a + b);
}

// name of the function is add
add(2, 3);
```
```javascript
// IIFE
(function sayHello() {
    console.log("Hello!");
})();
```
```javascript
// Arrow function
const square = (x) => x * x;
```
```javascript
// Anonymous function (assigned to a variable)
const multiply = function(a, b) {
    return a * b;
};

// or

const multiply = (a, b) => a * b; // using arrow function
```
---

# 4. JavaScript Functions and Prototypes

## Anatomy of a Function

- A **function** is a block of code that can be **called from any point** in a script after being declared.

A function is made up of the following parts:

| Part | Description |
|---|---|
| `function` keyword | Declares the start of a function. |
| **Name** | Identifies the function. |
| **Parentheses** | Contain optional **parameter arguments**. |
| **Curly braces** | Contain the function's **logic**. |
| **Return statement** | Optional — the **last statement**, returns control back to whatever called the function. |

### Example: `add` Function

```javascript
function add(n, m) {
    return n + m;
}

var x = add(1, 2); // returns 3
x = add(1.23, 3.45); // returns 4.68
x = add("hello", "world"); // returns "helloworld"
```

- The following example defines a function named `add`.
- Takes **two parameter arguments** and returns their **sum** — or **concatenates** them if they are strings.
- Notice: **no data type** is specified for the arguments — data types are determined by the **values passed in**.
- There is **no specific return type** declared — the function returns whatever type is required.
- The action depends on the data provided:
  - If values can be interpreted as **numbers**, they are **added**.
  - If values can be interpreted as **strings**, they are **concatenated**.


## Custom Objects with Constructor Functions

### Example: `Car` Function

```javascript
function Car(make, model, year) {
    this.make = make;
    this.model = model;
    this.year = year;

    this.getName = function() {
        return this.make + " " + this.model + " " + this.year;
    }
}

var c = new Car("Meridian", "Saber GT", 2012);
alert(c.getName()); // displays "Meridian Saber GT 2012"
```

- Declares a function named `Car` that accepts **three arguments** as parameters.
- `var c = new Car("Meridian", "Saber GT", 2012)` specifically runs the function, creating a new **Car instance**.
- Inside the `Car` function, the keyword **`this`** refers to the **current instance** of the Car object being created (in this case, the instance associated with variable `c`).
- Using `this` differentiates between **global** and **local** instances of a variable:
  - `model` (without `this`) refers to the **argument** passed into the function.
  - `this.model` refers to the **property** associated with the **current instance** of the Car object.


## Prototypes

```javascript
function Car(make, model, year) {
    this.make = make;
    this.model = model;
    this.year = year;
}
```

- **Prototypes** allow you to easily define **properties and methods** for **all instances** of a particular object.
- All JavaScript objects created with the **`new`** keyword **inherit** properties and methods from a prototype.
- Example: the `Car` object inherits `make`, `model`, and `year` properties from the constructor function — implicitly defined in the **Car prototype**.
- When a Car object is created, it inherits **all properties and methods** defined by that prototype.

### Prototypes vs. Direct Object Modification

| Approach | Behavior |
|---|---|
| **Modifying the constructor function directly** | To add a new property, you must add it **directly to the function** as an additional argument — it **cannot** be done just by calling the object itself. |
| **Modifying the prototype** | You can add a property or method with **just one call** — since **all objects have a prototype property**, this is an **easier way** to add properties and functions. |

- Any object that gets **instantiated** inherits the **current state** of the prototype.
- If a prototype **changes**, **all objects using it** automatically inherit the new properties and functions.
- One way to change a prototype is via a **script** that can **override** prototype properties and functions.

### Example: Adding a Method via Prototype

```javascript
Car.prototype.getName = function() {
    return this.make + " " + this.model + " " + this.year;
}
```

- Adds a method called `getName` to the **Car prototype**.
- Now, when a Car object is instantiated, it also includes the `getName` function, which returns the **make, model, and year**.
- **All existing instances** of the Car object also inherit the `getName` method.


## Self-Executing (Auto-Invocation) Functions

- Regular functions are usually **declared first** and not run until specifically called.
- **Auto-invocation** (or **self-executing**) functions start running **immediately** after being declared.
- Functions and variables **inside** a self-executing function are only available to code **inside** that function.
- Auto-invocation functions can also be **unnamed/anonymous** functions.

### Example

```javascript
(function() {
    // statements
})();
```

- Often used to **initialize data** or **declare DOM elements** on a page.

---

# 5. Introduction to Arrays

## What is an Array?

- An **array** is a **data structure** used to **store and organize a collection of values**.
- Values can be of various **data types** — numbers, strings, objects, or even other arrays.
- Arrays are one of the **most commonly used** data structures in JavaScript and play a crucial role in **grouping related data together**.


## Array Order and Indexing

- Arrays in JavaScript are **ordered** — elements are stored in a **specific sequence**, and each is accessible by its **index/position**.
- Arrays are **zero-indexed**:
  - First element → index `0`
  - Second element → index `1`
  - and so on.
- Individual elements can be **accessed and manipulated** using their indices.

<p align="left">
  <img src="../../images/array_index.png" width="450">
</p>

## Creating an Array

- Arrays can be created using **square brackets `[]`**.
- Elements are separated by **commas**.

```javascript
const fruits = ["apple", "banana", "cherry"];
```

### Accessing Array Elements

- Since arrays are **zero-indexed**, individual elements can be accessed using their index.

```javascript
const fruits = ["apple", "banana", "cherry"];
const firstFruit = fruits[0];   // "apple"
const secondFruit = fruits[1];  // "banana"
```
- `fruits[0]` accesses the **first element**.
- `fruits[1]` accesses the **second element**.

### Finding Array Length

- Use the **`length`** property to find how many elements are in an array.

```javascript
const fruits = ["apple", "banana", "cherry"];
const numFruits = fruits.length; // 3
```


## Array Mutability

- Arrays in JavaScript are **mutable**.
- You can **change, add, or remove** elements after creating an array.

```javascript
const fruits = ["apple", "banana", "cherry"];
fruits[2] = "strawberry"; // changes "cherry" to "strawberry"

// fruits is now: ["apple", "banana", "strawberry"]
```


## Built-in Array Methods

JavaScript provides many built-in methods to perform operations on arrays, including:

- `push`
- `pop`
- `shift`
- `unshift`
- `splice`
- `slice`
- `concat`
- `map`
- `filter`
- ...and many more.

### Example: `push` and `pop`

```javascript
const fruits = ["apple", "banana", "cherry"];
fruits.push("orange");  // Adding an element to the end

// Updated array
// fruits: ["apple", "banana", "cherry", "orange"]
```
```javascript
const fruits = ["apple", "banana", "cherry"];
fruits.pop();  // Removing the last element, which is cherry, according to the arrray

// Updated array
// fruits: ["apple", "banana"]
```

- `fruits.push("orange")` adds `"orange"` to the **end** of the array.
- `fruits.pop()` removes the **last element** from the array.


## Nested Arrays

- Arrays can contain **other arrays**, allowing you to create **multidimensional arrays** or complex data structures.
- Useful for handling **structured data**.

### Example: `matrix`

```javascript
const matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]];
```

- Contains **three subarrays**, each representing a **row** in a matrix — a nested array structure.
- Useful for handling and processing **two-dimensional data** in applications and algorithms.


## Common Use Cases

- Arrays are frequently used for tasks such as:

    - Storing **lists of items**.
    - **Iterating** through data.
    - Implementing **stacks and queues**.
    - Managing data in **tables and grids**.


- Arrays are **versatile and adaptable** — a fundamental tool for developers.


## Array Loops

- You can iterate through array elements using:

    - **Loops** — e.g., `for` loops.
    - **Modern methods** — `forEach`, `map`, `filter`, `reduce`.

- Array iteration is a powerful way to **process and manipulate array elements**.

---

# 6. Array Methods

## Introduction to Array Methods

- JavaScript arrays come with a rich set of **built-in functions**, often called **array methods**.
- Array methods simplify common array operations.
- These methods provide convenient ways to **iterate, filter, transform, aggregate, and search** for data.

## Types of Array Methods
Common array methods: 
- **`forEach`**
- **`map`**
- **`filter`**
- **`reduce`**
- **`find`**.


## `forEach` Method

- **Iterates** through an array and applies a provided function to **each element**.
- Commonly used to perform a specific action for each element **without creating a new array**.

### Example: Sending Welcome Emails

```javascript
function sendWelcomeEmail(email) {
    console.log(`Welcome email sent to ${email}`);
}

const users = [
    { name: 'Alice', email: 'alice@example.com' },
    { name: 'Bob', email: 'bob@example.com' },
    { name: 'Charlie', email: 'charlie@example.com' },
];

users.forEach((user) => {
    sendWelcomeEmail(user.email);
});

/*
Output:

Welcome email sent to alice@example.com
Welcome email sent to bob@example.com
Welcome email sent to charlie@example.com
*/
```

- `sendWelcomeEmail()` is a function that logs a welcome email message for a given email address.
- `users` is an array containing user objects with **name** and **email** properties.
- `users.forEach()` iterates through the array.
- For each user, the arrow function receives the current **user object**.
- `sendWelcomeEmail(user.email)` calls the function using the user's email address.
- The result is a message in the console indicating that welcome emails have been sent to each user's email address.


## `map` Method

- The **`map()`** method creates a **new array** by applying a provided function to **each element** in the original array.
- Perfect for **transforming data without modifying the original array**.

### Example: Displaying Product Prices

```javascript
const products = [
    { name: 'Laptop', price: 1000 },
    { name: 'Smartphone', price: 500 },
    { name: 'Tablet', price: 300 },
];

products.map((product) => {
    console.log(`The price of ${product.name} is $${product.price}`);
});

/*
Output:

The price of Laptop is $1000
The price of Smartphone is $500
The price of Tablet is $300
*/
```

- `products` is an array containing objects with **name** and **price** properties.
- The `map()` method iterates through the `products` array.
- The provided arrow function executes for each product.
- The current product object is stored in the `product` parameter.
- `console.log()` displays the product name and price.
- The **template string** uses placeholders to insert the actual product values.


## `filter` Method

- The **`filter()`** method creates a **new array** containing only elements that pass a **specified condition**.
- Useful for **extracting specific data** from an array.

### Example: Filtering Products by Price Range

```javascript
const products = [
    { name: 'Laptop', price: 1000 },
    { name: 'Smartphone', price: 500 },
    { name: 'Tablet', price: 300 },
    { name: 'Monitor', price: 250 },
    { name: 'Keyboard', price: 50 },
];

function filterProductsByPriceRange(products, minPrice, maxPrice) {
    return products.filter((product) => 
        product.price >= minPrice && product.price <= maxPrice
    );
}

const minPrice = 100; // Minimum price threshold
const maxPrice = 500; // Maximum price threshold

const filteredProducts = filterProductsByPriceRange(
    products,
    minPrice,
    maxPrice
);

filteredProducts.forEach((product) => {
    console.log(`${product.name} is of $${product.price}`);
});

/*
Output:

Smartphone is of $500
Tablet is of $300
Monitor is of $250
*/
```

- `products` stores product data.
- `filterProductsByPriceRange()` is a function that accepts **three parameters**:
  - `products`
  - `minPrice`
  - `maxPrice`
- `products.filter()` filters the product array based on the specified criteria.
- `minPrice` and `maxPrice` define the **price range**.
- `filteredProducts` stores the products that match the specified price range.
- `filteredProducts.forEach()` iterates through the filtered products.
- `console.log()` displays the product names and prices within the specified range.


## `reduce` Method

- The **`reduce()`** method reduces an array to a **single value** by applying a function to each element.
- Excellent for **aggregating data**.

### Example: Calculating Total Order Value

```javascript
const orderPrices = [50, 30, 25, 40, 15];

const totalOrderValue = orderPrices.reduce((total, price) => total + price, 0);

console.log('The total value of the order is', totalOrderValue);

// Output:
// The total value of the order is 160
```

- `orderPrices` stores the order price data.
- `totalOrderValue` stores the calculated total.
- `orderPrices.reduce()` iterates through the array and **accumulates the values**.
- The arrow function adds each price to the accumulated `total`.
- `0` is used as the initial value for the accumulator.
- After the iteration is complete, `reduce()` returns the final total order value.
- In this example, the total order value is **160**.

## `find` Method

- The **`find()`** method returns the **first element** in an array that satisfies a **specified condition**.
- Useful for **searching for specific data**.

### Example: Finding an Employee by ID

```javascript
const employees = [
    {
        id: 1,
        name: 'Alice',
        Eid: 'EMP001',
        'Contact details': 'alice@example.com',
        Role: 'Manager',
        Designation: 'Project Manager',
        Experience: '5 years'
    },
    {
        id: 2,
        name: 'Bob',
        Eid: 'EMP002',
        'Contact details': 'bob@example.com',
        Role: 'Engineer',
        Designation: 'Software Engineer',
        Experience: '3 years'
    },
    {
        id: 3,
        name: 'Charlie',
        Eid: 'EMP003',
        'Contact details': 'charlie@example.com',
        Role: 'Analyst',
        Designation: 'Data Analyst',
        Experience: '2 years'
    }
];

const employee = employees.find((e) => e.id === 2);

console.log(`Details of the employee
name: ${employee.name}
Eid: ${employee.Eid}
Contact details: ${employee['Contact details']}
Role: ${employee.Role}
Designation: ${employee.Designation}
Experience: ${employee.Experience}`);

/*
Output:

Details of the employee
name: Bob
Eid: EMP002
Contact details: bob@example.com
Role: Engineer
Designation: Software Engineer
Experience: 3 years
*/
```

- `employees` stores employee data with various properties.
- `employees.find()` searches for an employee based on a specific condition.
- The condition checks whether the employee's `id` is equal to `2`.
- The first employee that satisfies the condition is stored in the `employee` variable.
- Template literals use `${}` to insert values into the output.
- For example, `${employee.name}` inserts the employee's name.
- The code displays the details of the employee whose ID is `2`.

- If no employee satisfies the specified condition, `find()` returns **`undefined`**.
