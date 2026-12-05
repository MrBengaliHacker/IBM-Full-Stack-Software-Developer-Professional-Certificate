# 1. Introduction to Front-end Frameworks and React

## Libraries vs. Frameworks

Developers use libraries and frameworks frequently in software development. Each serves a unique role and purpose.

### Library

- A repository of prewritten code segments that provide reusable functions and routines for use by other programs or applications.
- Often targets specific tasks or functionalities.
- Developers integrate it into their codebase as required.
- **Examples:** jQuery, Lodash, D3.js, React

### Framework

- A comprehensive software development platform that provides the foundation and structure for building entire applications.
- Imposes a particular architecture and provides tools, libraries, and guidelines to streamline development.
- Addresses broader concerns, including:
  - Handling user requests
  - Managing data flow
  - Structuring the application's overall architecture
- **Examples:** AngularJS, Ember JS, Svelte, Vue.js

### Comparison

| Aspect | Library | Framework |
| --- | --- | --- |
| Scope | Specific tasks or functionalities | Foundation and structure for entire applications |
| Architecture | Integrated into the codebase as required | Imposes a particular architecture |
| Concerns addressed | Specific functionalities | Broader concerns (user requests, data flow, overall architecture) |

## Front-end Frameworks

- A specialized type of framework used in web development.
- Focus on building the **user-facing side** of web applications.
- Leverage HTML, CSS, and JavaScript to create dynamic and interactive user interfaces (UIs).
- The UIs communicate with the server behind the scenes.
- **Popular examples:** React, AngularJS, Vue.js

## React

- An open-source JavaScript library developed by **Meta**, the company that runs Facebook and Instagram.
- Facilitates the creation of dynamic and interactive user interfaces for web applications.
- Widely adopted by developers to build modern web applications.

### Features of React

1. Component-based architecture
2. Declarative syntax
3. Virtual DOM
4. One-way data binding
5. JavaScript XML (JSX)
6. Hooks

### 1. Component-Based Architecture

- React's flexible component-based architecture enables the creation of **reusable UI elements**.
- Developers build UIs by composing independent components, each representing a specific web page feature.
- Example: a website can be divided into a header, left and right sidebars, and a footer.
- This modular approach lets developers encapsulate UI functionality in individual files.
- Components can be reused across multiple pages without duplicating code.

### 2. Declarative Syntax

- React updates how the UI should behave when data or state changes.
- Developers focus only on specifying the intended UI behavior.
- React efficiently manages the underlying DOM.
- In essence, developers instruct React on **what** to do rather than **how** to do it.

### 3. Virtual DOM

- React uses a virtual DOM instead of direct manipulation.
- When changes occur in any component, React generates virtual DOM copies.
- It then compares them with the real DOM and updates only the essential segments.
- This optimizes performance and improves speed by minimizing unnecessary DOM modifications.

### 4. One-Way Data Binding

- Data flows unidirectionally, from parent to child components.
- This simplifies data management.
- It reduces the risk of bugs caused by an inconsistent state.

### 5. JSX (JavaScript XML)

- A JavaScript syntax extension that enables HTML-like code within JavaScript.
- Makes creating and visualizing UI components easier.
- Seamlessly integrates HTML and JavaScript.

### 6. Hooks

- A feature introduced in **React 16.8**.
- Allow developers to handle state and other React features seamlessly.
- Eliminate the need for class-based coding.
- Simplify component logic, promote code reuse, and make it easier to manage stateful behavior.

---

# 2. Understand React Structure

## Introduction to Build Tools

### CRA (Create React App)

- A React project can be created using the CRA tool.
- `npx create-react-app app-name`
- It also installs some files and folders that may not be required for the project.
- As a result, this tool can lead to a large file size.

### Vite

- React officials have come up with a new tool: **Vite**.
- `npx create vite@latest`
- Vite is a build tool and an improved development tool for front-end projects in the current web development scenario.
- It can be used with React, Angular, or plain JavaScript, as well as any new JavaScript library or system.
- It speeds up the building and development of web projects by making optimum use of how current browsers handle JavaScript modules.
- Code is bundled **only when required**, which speeds up programming and building time.


## Steps to Creating React Project with Vite

1. Write the `npm create vite@latest` command in the terminal of your code editor.
2. Give the project name.
   - A list of frameworks will be displayed.
   - Select **React** using the arrow keys.

<p align="left">
  <img src="../../Images/vite.jpg">
</p>


3. Select **JavaScript** as the scripting language to work with.
   - A folder will be created with the given project name.

<p align="left">
  <img src="../../Images/vite2.jpg">
</p>

<p align="left">
  <img src="../../Images/vite3.jpg">
</p>

4. The terminal gives instructions to start working on the project:

```bash
   cd learning_react
   npm install
   npm run dev
```

   | Command | Purpose |
   | --- | --- |
   | `cd learning_react` | Navigates to the location of your React project |
   | `npm install` | Installs all essential files and packages needed to run the React project |
   | `npm run dev` | Initiates the React application, rendering it within a web browser |

5. The link and port number will be displayed, which can be used to open the React application in any browser.

<p align="left">
  <img src="../../Images/vite4.jpg">
</p>

6. The `npm run dev` command displays the output in the browser.

<p align="left">
  <img src="../../Images/vite5.jpg">
</p>

## React Folder Structure

<p align="left">
  <img src="../../Images/folder_structure.jpg">
</p>

- Navigate inside the React project from the **Explorer** section of the code editor to see the structure.
- After creating a React project with Vite, the folder structure consists of the following directories and files.

### Directories

#### `node_modules`

- Contains all the dependencies installed through NPM or Yarn.

#### `public`

- Contains static assets like HTML files, images, and fonts.
- The HTML file serves as the entry point for the React application.

#### `src`

- Contains the source code for the React application.
- Contains these files:
  - `App.jsx`
  - `App.css`
  - `main.jsx`
  - `index.css`

| File | Description |
| --- | --- |
| `main.jsx` | Entry point for the React application. Renders the root component into the HTML file located in the public directory. |
| `App.jsx` | Represents the root component of the React application. May contain other components and logic to compose the UI. Contains the boilerplate template for React. |

### Other Files

| File | Description |
| --- | --- |
| `package.json` | Contains metadata about the project and dependencies. Also includes scripts for running, building, and testing the application. |
| `vite.config.js` | Contains configuration settings for the Vite build tool, such as customizing the build process, specifying plug-ins, and configuring development server options. |
| `.gitignore` | Specifies which files and directories should be ignored by Git version control. |
| `README.md` | Provides information about the project, including setup instructions, usage guidelines, and project documentation. |
| `index.html` | A fundamental part of web development projects, serving as the entry point for web applications. |
| `eslintrc.cjs` | A configuration file used by ESLint, a popular linting tool for JavaScript. The `.cjs` extension indicates a CommonJS module, which follows the CommonJS module format for Node.js applications. |

Once the project is set up, you can start building the application by creating more folders and files.

---

# 3. Introduction to ES6

## What is ES6?

- **ES** is short for **ECMAScript**.
- **ECMA** is a standards organization that creates a wide range of global information and communications technology standards.
- JavaScript adheres to the ECMA specification **ES6**, which came out in 2015.
- Newer versions of ES are named after the year of release. The most recent mentioned is **ECMAScript 2020**.
- **ES.next** is a dynamic name used to refer to the forthcoming version of ECMAScript.
- ES6 is a version with changes that had a major impact.

### JavaScript ES6: New Features

1. `let`
2. `const`
3. `Arrow functions`
4. `Promises`
5. `Class`

## 1. `let` and `const`

### `var`

- A `var` has a **global scope**.
- Once declared, a `var` can be used or referred to from anywhere in the code.
- This is challenging, especially in huge projects with many variables to maintain.

### `let`

- ES6 adds `let` and `const` in addition to `var`.
- `let` restricts the scope of a variable to the block where it was declared.
- This limited scope is called **local scope**.

```js
{
  let num = 5;
  console.log(num);
  num = 6;
  console.log(num);
}
  console.log(num);
```
- `num` has scope just within its block, so line 7 throws an error because `num` is out of scope.

### `const`

- Declares constants whose values cannot be changed.

```js
const num = 5;
console.log(num);
num = 6;
console.log(num);
```
- line 3 throws an error because `num` is defined as a constant whose value is 5.

| Keyword | Scope / Behavior |
| --- | --- |
| `var` | Global scope |
| `let` | Local scope, restricted to the block where it is declared |
| `const` | Constant value that cannot be changed |

> Both `let` and `const` can be used in React programming.

## 2. Arrow Functions

- Allow you to declare functions the same way you declare variables.
- A shorter and cleaner way to work with functions.

### Older ES5 JavaScript
```js
function sayHello() {
  console.log("ES6 function - Hello World!")
}
```
### ES6 JavaScript
```js
const sayHello = () => 
  console.log("ES6 function - Hello World!")
```
- A function can be declared with `let` and `const`, just like a variable.
- This function does not take any parameters and has only one statement.
- There are no curly brackets.
- Arrow functions are called like normal functions.
- They can be passed as parameters for callbacks.

```js
const sayHello = () => console.log("Hello World!");
setTimeout(sayHello,1000);
```
- The arrow function `sayHello` is passed as a callback parameter to `setTimeout`().

### Arrow Functions with Parameters
- Take parameters like normal functions.
- Can return a data type or an object.

#### 1. One parameter

```js
const oneParamArrowFunc = name => { return "hello" + name };
```
- This is a function that takes one parameter.
- The function brackets around the parameter are not mandatory.
- There is only one line of code, but because the code returns a value, it must be in curly brackets.

#### 2. Two parameters, no return

```js
const twoParamsArrowFuncWithoutReturn = (first, last) =>
  console.log("hello" + first + " " + last);
```
- This is a function that takes two parameters.
- The function brackets must be put around the parameters list.
- This function has just one line of code and returns nothing, so it does not need curly brackets.

#### 3. Two parameters, returns one value

```js
const twoParamsArrowFuncWithReturn = (first, last) => {
  return "hello" + first + " " + last };
```

#### 4. Two parameters, two lines of code

```js
const twoParamsTwoLinesArrowFunc = (first, last) => {
  const greeting = "hello"; return greeting + " " + first + " " + last; }
```

## 3. Promises

- A **promise** object represents the eventual completion of an asynchronous operation and its return value.

### States of a Promise

| State | Meaning |
| --- | --- |
| **Pending** | The state when an asynchronous operation is invoked |
| **Fulfilled** | The operation executes successfully |
| **Rejected** | The operation fails |

### Examples

**Example 1**

```js
let promiseArgument = (resolve, reject) => {
  setTimeout(() => {
    let currTime = new Date().getTime();
    if(currTime % 2 === 0) {
      resolve("Success!");
    } else {
      reject("Failed!!!");
    }
  }, 2000);
}

let myPromise = new Promise(promiseArgument);
```
- An arrow function promise argument takes two parameters: `resolve` and `reject`.
- If the current time in milliseconds is divisible by two, the arrow function invokes `resolve` with `success` as a parameter.
- If not, it invokes `reject` with `failed` as a parameter.
- This function is passed to the constructor of the promise object.

**Example 2**

```js
let myPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    let currTime = new Date().getTime();
    if(currTime % 2 === 0) {
      resolve("Success!");
    } else {
      reject("Failed!!!");
    }
  }, 2000);
});

myPromise
  .then((message) => console.log(message))
  .catch((error) => console.error(error));
```
- Instead of defining the promise argument separately, the function is passed directly as an argument to the promise constructor.

The behavior in both cases is identical.

## 4. Class

- Object-oriented programming was made feasible in JavaScript with the introduction of **class**.
- A class is a template or blueprint for creating objects.
- Classes in JavaScript are built on **prototypes**.
- A prototype is a property of all JavaScript objects, including functions.

### Function Prototype

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}

let person1 = new Person("Jason", 20);
console.log(person1);
console.log(person1.name);
console.log(person1.age);
```
- A function can be used to create an object instance.
- Here, `this` refers to the current object.
- Not all object-oriented programming concepts are available with function prototypes.
- The concept of class was built on the premise of function prototype to extend object-oriented programming to JavaScript.
- Example (`person1`):
  - The first console log prints the entire prototype of the `person1` object.
  - The second console log prints the name.
  - The third console log prints the age.

### Class

```js
class Rectangle {
  constructor(height, width) {
    this.height = height;
    this.width = width;

    console.log("Rectangle Created");
    console.log("Height " + this.height);
    console.log("Width " + this.width);
  }
};

let myRectangle = new Rectangle(10, 5);
```
- A class can have a **constructor**, a method that is called when you want to create an object of the class.
- The **body** of the class is the part inside curly brackets.
- Example (`Rectangle`):
  - `Rectangle` is the general class and the blueprint.
  - All rectangles have some height and width, which are the properties.
  - When you create a rectangle object, you pass the height and width as parameters to the constructor.
  - `myRectangle` is an object constructed with the `Rectangle` class.
- An **object** of the class is created using the `new` keyword.
- The properties are set on the current object being created using `this`.

### Inheritance

- In JavaScript ES6, a class can inherit from another class.
- The subclass inherits all the attributes and methods of the superclass.
- React components use inheritance to build user-defined components.
- The subclass has a special privilege to call the superclass constructor with the `super()` method call.

```js
class Square extends Rectangle {
  constructor(height, width) {
    super(height, width);
  }
}

let mySquare = new Square(5, 5);
```

---

# 4. Introduction to JSX

## What is JSX?

- JSX combines JavaScript with HTML.
- JSX makes building user interfaces more conceptual.
- It reads similarly to HTML yet also supports JavaScript expressions.
- JSX is short for **JavaScript Syntax Extension** and is also called **JavaScript XML**.

## JSX Syntax

- JSX syntax looks like XML or HTML.
- It uses elements enclosed in angle brackets (`</>`) to indicate how the elements appear on screen to the user.
- Example: a sample JSX code snippet that displays a heading reading "This is a sample JSX code snippet".

```jsx
const myHeader = <h1>This is a sample JSX code snippet</h1>
```
  - The code looks like HTML, but it contains a JavaScript-like variable.
  - This is neither HTML nor JavaScript. It is JSX.
- JSX syntax is used to create **React elements**.
- React then renders these elements to the document object model (**DOM**).

## Why JSX Needs to be Compiled

- Browsers do not understand JSX.
- **Babel** is used to compile JSX code and transform it into standard JavaScript objects.
- The JavaScript engine then parses these objects.
- The command **create-react-app** can be used to handle the compilation.

## Benefits of JSX

1. **Easier to understand and modify:** People who do not know JavaScript or other programming languages can understand and modify it more readily.
2. **Familiar to markup users:** People who use markup languages such as HTML will find JSX more familiar than JavaScript alone.
3. **Earlier error detection:** When a compiler transforms the JSX, errors that might be difficult to spot otherwise are found earlier.
4. **Simple and elegant code:** JSX keeps code simple and elegant with its use of inline styles.
5. **Better performance:** JSX outperforms JavaScript because it optimizes during the translation to JavaScript.
6. **Security:** JSX automatically handles output sanitation issues, such as converting expressions to strings. This prevents attackers from embedding an executable script before rendering.

## JSX vs. JavaScript Function Calls

### React component using JSX

```jsx
function App() {
  return (
    <div>
      <p>This is a sample list</p>
      <ul>
        <li>List item no. 1</li>
        <li>List item no. 2</li>
      </ul>
    </div>
  );
}
```
- The lecture example creates a `div` element with a list of two items that display items number 1 and 2.
- The `App` function contains code that looks extremely similar to plain HTML.
- It uses the same XML-based syntax.

### Same code using JavaScript function calls

```js
function App() {
  return React.createElement(
    "div",
    null,
    React.createElement("p", null, "This is a sample list"),
    React.createElement(
      "ul",
      null,
      React.createElement("li", null, "List item no. 1"),
      React.createElement("li", null, "List item no. 2")
    )
  );
}
```
- The logic is more difficult to read and understand.
- The code is ugly and difficult to maintain.

> JSX combines the beauty of HTML with the power of JavaScript.

---

## CRA vs. Vite (Reading)

### Create React App (CRA)

- A development tool introduced by the React team to help developers create React applications.
- Sets up a development environment with all the necessary configurations and dependencies preconfigured.
- Provides a standard build toolchain based on **Webpack**, with module reloading, ES6+ syntax support, and production-ready builds.
- A reliable and robust solution for beginners building small to medium-sized applications.

```bash
npx create-react-app your-app-name
```

### Vite

- Created by Evan You, the creator of Vue.js.
- A fast development build tool for JavaScript projects, including multiple JavaScript frameworks.
- Uses modern ES module imports and native browser support for ES modules, giving very fast hot module replacement and server start times.
- Uses **Rollup** for bundling, resulting in faster build times and better performance, especially for larger projects.
- Supports TypeScript, JSX, and CSS preprocessors out of the box, without additional configuration.

```bash
npm create vite@latest
```

- The command presents different frameworks and libraries. Select **React** to create a React project.

### Importance of Vite

1. **Speed:** Reduces development server startup time and offers fast hot module replacement.
2. **Modern JavaScript support:** Supports modern features and syntax without complex configuration.
3. **Simplicity:** Minimal and straightforward configuration compared to traditional build tools like Webpack.
4. **Optimized builds:** Rollup enables efficient tree-shaking and code-splitting, giving smaller and faster production builds.
5. **Community adoption:** Growing popularity means continued development and support, with a growing ecosystem of plugins and tools.

### CRA vs. Vite

| Aspect | CRA | Vite |
| --- | --- | --- |
| Bundler | Webpack | Rollup |
| Size | 279 MB | 55.2 MB |
| Size on disk | 323 MB | 64.8 MB |
| Contains | 39,295 files, 5,028 folders | 6,713 files, 815 folders |
| React structure | Large size | Smaller size |

### Conclusion

- CRA remains a solid choice for many React projects.
- Vite is a compelling alternative, especially for faster development times and modern JavaScript support.

---

## Summary: Building Rich Front-End Applications with React and ES6

- Libraries offer reusable code components, while frameworks provide a comprehensive structure for building applications.
- React features include component-based architecture, declarative syntax, virtual DOM optimization, one-way data binding, JSX integration, and React Hooks employment.
- React projects can be created using Create React App (CRA), with Vite as an alternative tool. Vite optimizes web project development by leveraging modern browser capabilities.
- New features introduced in JavaScript as part of ES6 are `let`, `const`, `arrow functions`, `promises`, and `class`.
- JSX is an extension to JavaScript that transforms HTML-like text found in JavaScript files into standard JavaScript objects.