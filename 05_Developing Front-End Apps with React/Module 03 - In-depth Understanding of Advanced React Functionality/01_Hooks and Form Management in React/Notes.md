# 1. Hooks

## What are Hooks?

- Introduced in React version 16.8, hooks alleviate many challenges posed by writing class components.
- Hooks provide a way to write functional components with the same capabilities as class components.
- You can access a component's state using hooks with function components.
- The component preserves its state when it updates and re-renders.
- Function components now provide the same functionality as class components, with less complexity in the code.
- Hooks enable you to hook into React state and lifecycle features from function components.
- You can even write customized hooks. A custom hook can be written once and used in multiple components instead of duplicating code from one component to another.


## Advantages of Hooks

- Easier to read code.
- Code chunks become more manageable in size.
- Hooks help optimize your code, enabling you to write code producing complex behaviors in the UI.
- They simplify your code.
- Hooks help you handle events and subsequent logic without classes.
- Hooks also provide a performance boost to your components.


## Best Practices

- Hooks can only be used with function components.
- You must call a hook at the top level of a component tree. In other words, you cannot call hooks within child components.
- You cannot call a hook from a normal JavaScript function.
- You cannot call hooks inside loops, conditional statements, or nested functions.

### Versioning and Setup

- Hooks require the Node.js version 6 JavaScript platform.
- They use the Node Package Manager (NPM) version 5.2 or higher.
- Use the following command to set up your React app using Vite:

```bash
npm create vite@latest my-app --template react
```

- It simplifies configuration and the need for multiple build tools, and automatically optimizes your app.


## Commonly Used Hooks

| Hook | Purpose |
| --- | --- |
| `useState` | Allows you to access the state of the component in your function component. |
| `useEffect` | Manages side effects such as document changes and HTTP requests. Use it if you need to fetch data from a database. |
| `useContext` | Manages context changes and provides access to a context. |
| `useReducer` | Manages Redux state changes. Like a light form of Redux, it provides a `dispatch` function and a state while taking a reducer and an initial state. (Redux is covered in another lesson.) |


## Custom Hooks

- Custom React hooks let you add unique functionality to your React applications.
- You name a custom hook with `use` as a prefix. For example, `useLocalStorage` or `useAuthentication`.
- A custom hook is a new composition of one or multiple hooks.
- Since hooks can be treated as functions, they have the same features. You can reuse and combine them as needed.


## Example of Hooks

```jsx
import React, { useState } from 'react';
function CntApp() {
  // Declare a new state variable "count"
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>You clicked {count} many times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
export default CntApp;
```

- The code imports the `useState` hook to access the component's local state.
- The hook returns values that are assigned using a destructured array.
- The current `count` state is the first array element, and the second variable (`setCount`) sets the count, allowing you to make updates.
- The initial count is passed as a parameter to the `useState` function.
- After that, you call this function from an event handler to use it.

---

# 2. Side-effects Management and Custom Hook

## What are Side Effects and `useEffect`?

- **`useEffect`** is a React hook that allows you to perform side effects in functional components.
- A **side effect** refers to any operation you need to execute as soon as the page loads, without calling those operations/functionalities separately—such as:
  - Fetching data from an API
  - Subscribing to events
  - Manipulating the DOM
  - Setting timers
- Side effects are actions that occur asynchronously and affect the application's state or UI.

## Example: `useEffect` and Side Effects (`SideEffect`)

Suppose we have a component that fetches a list of food items from an API and displays them.

```jsx
import React, { useState, useEffect } from 'react';

function SideEffect() {
  const [foods, setFoods] = useState([]);

  useEffect(() => {
    fetch('[https://api.npoint.io/d542b9ad99f501ab3dbf](https://api.npoint.io/d542b9ad99f501ab3dbf)')
      .then(response => response.json())
      .then(data => {
        console.log(data);
        setFoods(data);
      })
      .catch(error => console.error('Error fetching users:', error));
  }, []); // Empty dependency array means this effect runs only once when the component mounts

  return (
    <div>
      <h1>Food List</h1>
      <ul>
        {foods.map((food) => {
          return (
            <>
              <li><h1>{food.name}</h1></li>
              <p>{food.description}</p> <p>{food.price}</p>
              <p>{food.category}</p> <p>{food.ingredients}</p>
              <img src={food.image_url} alt="" height='100px' width='100px' />
            </>
          );
        })}
      </ul>
    </div>
  );
}

export default SideEffect;
```

### Explanation

- **State management with `useState`:**
  - The component declares a state variable named `foods` initialized with an empty array `[]`.
  - This variable later holds the data fetched from the API.
- **Performing side effects with `useEffect`:**
  - `useEffect` is used to execute the data-fetching side effect when the component mounts.
- **Data fetching:**
  - Inside `useEffect`, a `fetch` request is made to the specified API endpoint (`https://api.npoint.io/d542b9ad99f501ab3dbf`).
  - `fetch` returns a promise resolving to the server response.
  - `response.json()` parses the response body as JSON.
  - In the next `.then()` block, the parsed JSON `data` is logged to the console for debugging and passed to `setFoods(data)` to update the `foods` state.
  - If an error occurs, the `.catch()` block catches it and logs an error message to the console.
- **Rendering the fetched data:**
  - The JSX renders an unordered list (`ul`) of food items.
  - `foods.map()` iterates over the `foods` array and returns a list item (`li`) and details for each food item: `name`, `description`, `price`, `category`, `ingredients`, and an `<img>` tag using `food.image_url`.
- **Component export:**
  - The `SideEffect` component is exported as the default export so it can be used in other parts of the application.

## Dependencies in `useEffect`

- In React's `useEffect` hook, **dependencies** refer to variables or values used to determine when `useEffect` should run.
- Dependencies are specified as an array argument (the second argument) to `useEffect`.

| Dependency Type | Syntax | Behavior |
| --- | --- | --- |
| **Empty dependency array** | `useEffect(() => { ... }, []);` | Runs **only once** when the component loads (mounts) for the first time. Does not depend on any variable or state changes. |
| **Dependency array with values** | `useEffect(() => { ... }, [count]);` | Runs on initial render and **whenever any specified value changes** since the last render. |
| **Omitting the dependency array** | `useEffect(() => { ... });` | Runs **after every render** (initial render and every subsequent re-render), regardless of whether values changed. |

### 1. Empty Dependency Array (`[]`)

```jsx
useEffect(() => {
  fetch('[https://api.npoint.io/d542b9ad99f501ab3dbf](https://api.npoint.io/d542b9ad99f501ab3dbf)')
    .then(response => response.json())
    .then(data => {
      console.log(data);
      setFoods(data);
    })
    .catch(error => console.error('Error fetching users:', error));
}, []); // Empty dependency array means this effect runs only once when the component mounts
```

### 2. Dependency Array with Values

```jsx
const [count, setCount] = useState(0);

useEffect(() => {
  console.log(`Count updated: ${count}`);
}, [count]); // Runs only when count changes

// State update function
const increment = () => setCount(count + 1);
```

- React checks whether `count` has changed since the last render and reruns the effect only when `count` is updated.

### 3. Omitting the Dependency Array

```jsx
useEffect(() => {
  fetch('[https://api.npoint.io/d542b9ad99f501ab3dbf](https://api.npoint.io/d542b9ad99f501ab3dbf)')
    .then(response => response.json())
    .then(data => {
      console.log(data);
      setFoods(data);
    })
    .catch(error => console.error('Error fetching users:', error));
});
```

- Because no dependency array is provided, the effect executes after the initial render and after every re-render of the component.

## Custom Hooks

- A **custom hook** in React allows you to create reusable logic.
- Custom hooks let you abstract complex logic so you can easily reuse it across different components in your application.

### Example: `UseToggle` Custom Hook

```jsx
function UseToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = () => {
    setValue(!value);
  };

  return [value, toggle];
}

export default UseToggle;
```

- Manages a boolean `value` state initialized with `initialValue` (defaulting to `false`).
- Defines a `toggle` function that negates `value` using `setValue(!value)`.
- Returns `[value, toggle]` so any component using the hook can read the current state and trigger a toggle.

### Using the Custom Hook: `ToggleButton`

```jsx
function ToggleButton() {
  const [isToggled, toggle] = UseToggle(false);

  return (
    <div>
      <h1>Toggle Button</h1>
      <button onClick={toggle}>
        {isToggled ? 'ON' : 'OFF'}
      </button>
    </div>
  );
}

export default ToggleButton;
```

- Imports and calls `UseToggle(false)` to manage the button's toggle state.
- Destructures the returned values into `isToggled` (current boolean state) and `toggle` (function to switch between `true` and `false`).
- Renders a `<button>` with `onClick={toggle}` that displays `'ON'` when `isToggled` is `true` and `'OFF'` when `isToggled` is `false`.
- Clicking the button repeatedly toggles the displayed label between `OFF` and `ON`.

---

# 3. Connecting React to External Services

## What are External Services and APIs?

- **External services** are third-party platforms, applications, or systems that your application connects to over a network.
- These services are typically hosted outside your app's environment and provide additional features, tools, or data that your application may need.
- They allow your app to interact with external resources or services through **APIs (Application Programming Interfaces)**, enabling data exchange, feature integration, or service execution.
- **APIs** let your application communicate and exchange data with outside services offered by third parties.
  - APIs enable you to acquire data, execute operations, or add extra features to your application.
- Third-party services provide data you can retrieve using multiple API methods, such as the **`fetch` API method** and the **`axios` library**.

## Fetching Data with the `fetch` API Method

```js
const apiUrl = '[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)';
fetch(apiUrl)
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error('There was a problem with the fetch operation:', error);
  });
```

### Explanation

- **`apiUrl` constant:** stores the URL of the outside API from JSONPlaceholder (`https://jsonplaceholder.typicode.com/posts`), which is used to generate fake JSON data for testing and development.
- **`fetch(apiUrl)`:** sends a `GET` request to the specified `apiUrl`, starting the process of retrieving data from the outside API.
- **First `.then()`:** takes a callback function that runs when the fetch succeeds, receiving the `response` object. Calling `response.json()` parses the response body as JSON and returns a promise for working with that JSON data.
- **Second `.then()`:** takes a callback function that runs once JSON parsing is complete, receiving the parsed JSON `data` as an argument and logging it to the console.
- **`.catch()`:** handles any errors that occur during the fetch operation by taking a callback function that logs the error message to the console to assist with debugging.

## Fetching Data with Axios

- **Axios** is a popular JavaScript library for making HTTP requests from web browsers.
- Axios automatically handles the creation and execution of HTTP requests and provides additional features such as **automatic JSON parsing**, so there is no need to call `response.json()` separately as with `fetch`.

### Setup

```bash
npm install axios
```

### Example: `axios.get()`

```js
import axios from 'axios';
const apiUrl = '[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)';
axios.get(apiUrl)
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error('There was a problem with the fetch operation:', error);
  });
```

### Explanation

- **Installation & import:** install Axios with `npm install axios`, then import it using `import axios from 'axios';`.
- **`axios.get(apiUrl)`:** sends a `GET` request to the specified `apiUrl`.
- **`.then()`:** handles the successful API response. Because Axios parses JSON automatically, you access the data directly via `response.data` and log it to the console.
- **`.catch()`:** handles any errors during the request by logging the error to the console.
- This generates the same output as the `fetch` example, with less code executed.

## `fetch` API vs. Axios

| Aspect | `fetch` API | Axios |
| --- | --- | --- |
| **Installation** | Built into JavaScript / browsers (no install required) | Requires installing (`npm install axios`) and importing |
| **GET Request Syntax** | `fetch(apiUrl)` | `axios.get(apiUrl)` |
| **JSON Parsing** | Manual (`response.json()` in a separate `.then()` step) | Automatic (available directly at `response.data`) |
| **Error Handling** | `.catch(error => ...)` | `.catch(error => ...)` |
| **Code Executed** | More (requires extra `.then()` for JSON parsing) | Less (handles request creation and JSON parsing automatically) |

---

# 4. Implementing Forms

## Purpose of Forms

- **Forms** allow users to interact with data on a web page (e.g., user registration, surveys, or placing an order).
- Areas where users interact with data are called **fields**, including:
  - Text boxes
  - Drop-down menus
  - Radio buttons
  - Checkboxes
- Handling user input through a form requires:
  - **Input fields** for user interaction
  - **Submission logic** to tell the application when to accept the input (e.g., waiting until the user clicks a Submit button before accepting a password)
  - **Validation rules** to verify input values
- In React, you generally capture input on the client side and temporarily store it in **component state** rather than submitting information directly from the form to a server.
- While HTML provides form elements (`input`, `textarea`, `select`) whose state is managed by the browser, React uses component state to store input and updates it using the component's state setter (`setState` / hook setter).

### Form Validation Tasks

Generally, form validation involves four tasks (such as requiring a user to type a password twice and enforcing a minimum character count):

1. Getting the input
2. Managing and updating the form state
3. Validating input values
4. Displaying appropriate error messages

## Controlled vs. Uncontrolled Components

React form components can be **controlled** or **uncontrolled**.

| Aspect | Uncontrolled Components | Controlled Components |
| --- | --- | --- |
| **State Management** | Browser keeps track of form elements and stores values in the DOM's input node. | React component state explicitly manages the form data. |
| **Updating Values** | Inputs update automatically in the DOM. | Explicitly handle all state changes (e.g., key press, click, tap) via `onChange` handlers and `setState`/setter functions. |
| **Accessing Values** | Use a `ref` function to retrieve input values from the DOM. | Read directly from the component state (bound via the `value` attribute). |
| **Event Handlers** | No event handlers required when state changes. | Event handlers are required to update state variables. |
| **Code & Control** | Less code and easier to develop, but less robust with less control. | More code required, but more robust with full control over input data. |

## Example: Controlled Registration Form

This simple controlled component handles a registration form using the `useState` hook to track the `email` state.

```jsx
import React, { Component } from "react";

export default function App() {
  const [email, setEmail] = React.useState("");

  const handleSubmit = (event) => {
    console.log(`Email: ${email}`);
    event.preventDefault();
  };

  return (
    <form onSubmit={handleSubmit}>
      <h1>Registration</h1>
      <label>
        Email:
        <input
          name="email"
          value={email}
          onChange={e => setEmail(e.target.value)}
          required
        />
      </label>
      <button>Submit</button>
    </form>
  );
}
```

### Explanation

- **`React.useState("")`:** initializes the `email` state variable as an empty string and provides `setEmail` to update it.
- **`handleSubmit`:** runs when the form is submitted, logs `Email: ${email}` to the console, and calls `event.preventDefault()` to prevent default form submission behavior.
- **`<input>` attributes:** binds `value={email}` to component state and uses `onChange={e => setEmail(e.target.value)}` to update the state on every change, with `required` for basic validation.
- **`<button>Submit</button>`:** triggers the form's `onSubmit` handler when clicked.

## React Hook Form Library

- **React Hook Form** is a library that helps manage state and validation for React applications containing forms.
- **Key benefits:**
  - Reduces the amount of code developers need to write when creating forms
  - Improves performance by reducing/eliminating unnecessary form component re-rendering

### Installation

```bash
npm install react-hook-form
```