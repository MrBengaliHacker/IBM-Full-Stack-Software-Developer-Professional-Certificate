# 1. Working with Function Components: Props and Event Handling

## Props in Function Components

- In function components, properties are referred to as **props**.
- Props allow you to pass data from one component to another.
- A prop works similarly to an object.
- A prop stores the attributes of a component and allows you to pass these attributes from a parent component to its child.
- Props are **immutable**: the data is read-only, and you cannot change it within a child component.

### Example: `App` and `EmployeeData`

```jsx
function App() {
  return (
    <div>
      <EmployeeData name="John" />
    </div>
  );
}
```

- The `App` component functions as the primary component of the project.
- Inside the `App` function component, data is passed into a child component named `EmployeeData`.
- The `App`'s return statement assigns the `EmployeeData` component's `name` attribute the value "John".
- The lecture's examples do not include import or export statements.

### Accessing Props in the Child

```jsx
const EmployeeData = (props) => {
  return (
    <>
      <h1> {props.name} </h1>
    </>
  );
}
```

- The `props` parameter is passed into the `EmployeeData` component.
- You could give the object any name instead of `props`, but conventionally you should use `props` to improve readability.
- Inside the `h1` element within the return statement, you use `name` with the dot operator (`props.name`).
- The `props` object contains all the properties passed to a component.
- When you use a component and pass it an attribute such as `name="John"`, that attribute becomes a property of the `props` object within the component.

### Passing Data in Other Formats

```jsx
function App() {
  const employee_id = 111;
  return (
    <div>
      <EmployeeData name="John" employeeID={employee_id}
        dept_id={567} />
    </div>
  );
}
```

- In this version of the `App` component's return statement, a `const` named `employee_id` is declared and assigned the value `111`.
- This prop is passed dynamically to the `EmployeeData` component using curly braces.
- The `dept_id` prop is set to the static value `567` directly in the return statement, using curly braces around the value.
- This structure is the foundation for rendering UI elements and passing data within a React application.

### Similarity to Objects

```jsx
const EmployeeData = (props) => {
  return (
    <>
      <h1> {props.name} </h1>
      <div> {props.employeeID} </div>
      <div> {props.dept_id} </div>
    </>
  );
}
```

- You can access these details using the `props` object and render these attributes on the front end using the dot operator.

## Default Props

```jsx
EmployeeData.defaultProps = {
  dept_name: "Human Resources",
};
export default EmployeeData;
```

- You can define default values for a component's props.
- If the parent component does not provide a value for a particular prop, the child component uses the default value specified in its `defaultProps` object.
- This statement appears immediately before the export statement.
- Default values ensure consistent rendering even if the parent component does not explicitly provide them.
- Lecture example: if the parent component does not pass the `dept_name` attribute, the component supplies the default value "Human Resources".

## Props Principles

The principles behind the usefulness of props and function components are:

| Principle | Description |
| --- | --- |
| **Reusability** | Passing different props lets you create variations of the same component without duplicating code. You can customize the behavior and appearance of your components based on different conditions or data. |
| **Unidirectional data flow** | Makes it easy to see how data is passed and updated throughout your application, so errors are spotted easily. |
| **Customization** | You can write code that is simple yet robust. You can use the same components, and props provide flexibility. |
| **Composition** | Props facilitate communication among simpler components to build complex UIs. |

## Event Handling with Props

### Example: Annual Salary Increase

```jsx
function App() {
  const employee_id = 111;
  return (
    <div>
      <EmployeeData name="John" employeeId={employee_id}
        dept_id={567} increase={10000} />
    </div>
  );
}
```

- An attribute named `increase` is passed to the component.
- In the component named `Props`, the `useState` hook manages the state of the `showIncrease` value.
- `showIncrease` determines whether or not to display the annual salary increase information.
- Hooks and states are important parts of React function components.

### Hooks and `useState`

```jsx
const Props = (props) => {
  const [showIncrease, setShowIncrease] = useState(false);
  return (
    <>
      <h1>{props.name}</h1>
      <h2>{props.employeeId}</h2>
      <h2>{props.dept_id}</h2>
      <div>{props.dept_name}</div>
      <button onClick={() => setShowIncrease(!showIncrease)}>
        Click here to {showIncrease ? 'hide' : 'show'} the
        yearly increment
      </button>
      {showIncrease && <div>{props.increase}</div>}
    </>
  );
};
```

- The `useState` hook creates state variables.
- Here, the `showIncrease` variable holds a boolean value (initially `false`) indicating whether the app should display the annual salary increase data.
- When the user selects the button, it triggers an arrow function defined within the `onClick` event handler, which calls `setShowIncrease`.
- This function updates the state of `showIncrease`, which controls whether the UI displays the annual salary increase.
- The component uses the conditional double-and (`&&`) expression for conditional rendering.
  - If `showIncrease` is `true`, the yearly increase information displays within a `div` element.
  - Otherwise, the component does not display this value.

### Output

- When the `showIncrease` boolean value is `false`, the increase amount is not displayed.
- When the user clicks the button, the button label changes and the UI displays the value of the `increase` attribute.

---

# 2. Component Composition

## What is Component Composition?

- You can combine multiple components using composition.
- With function components, you combine multiple smaller components to create complex functionality.
- You can build a larger UI structure using small building blocks.

## Principles of Function Component Composition

1. Abstraction
2. Reusability
3. Hierarchy
4. Props and children
5. Higher-order components (HOCs)

### Abstraction

- You can make reusable components that encapsulate UI features.
- It provides a way to break down a large abstract UI into smaller chunks of code.
- Component composition allows you to reuse these chunks of code, making it easier to organize and maintain.
- You avoid duplicating the same code.

### Hierarchy

- Allows you to arrange components in a hierarchy with parent and child components.
- This hierarchical structure assists with organization and modular design.

### Props and Children

- Component composition allows you to pass data from one component to another easily.
- Props allow you to pass data from a parent component to its child.
- Components also allow you to pass an entire component into other components.

### Higher-Order Components (HOCs)

- You can write functions, called higher-order components, that accept components as input or return a component with enhanced functionality.
- HOCs allow you to add features to components, such as state management or logic, without modifying their implementation.

> The lecture lists **reusability** as a principle but explains reuse under abstraction.

## Example: A Blog for Novels

- The code examples encapsulate specific features to create a generic blog post for novels: title, author, type, and description.
- In a real application, you would organize these components into separate files for better code organization and maintainability.
- Each component implements one feature, and each has a similar structure.

### Title Component

```jsx
import React from 'react';
function Title({ title }) {
  return <h1>{title}</h1>;
}
export default Title;
```

Structure of each component:

1. Import the React library.
2. Define the function with its name and its parameter.
3. Return the formatted content.
4. Export the component.

### Components for Other Features

The author, description, and type components have the same structure as the title component. In each one, you change the function name and its parameter, change the HTML, and change the name of the exported component.

#### Author Component

```jsx
import React from 'react';
function Author({ author }) {
  return <p>Written by: {author}</p>;
}
export default Author;
```

#### Description Component

```jsx
import React from 'react';
function Description({ description }) {
  return <div>{description}</div>;
}
export default Description;
```

#### Type Component

```jsx
import React from 'react';
function Type({ type }) {
  return <div> It is of {type}</div>;
}
export default Type;
```


## Higher-Order Component Example: `NovelBlog`

```jsx
//import required components
function NovelBlog({ title, author, type, description }) {
  return (
    <div className="novel-post">
      <Title title={title} />
      <Author author={author} />
      <Type type={type} />
      <Description description={description} />
    </div>
  );
}

export default NovelBlog;
```

- This component pulls in the other components to create a page containing all of the data and formatting.
- Each component discussed is imported: title, author, type, and description.
- The function is named `NovelBlog`.
- It returns the component styled with appropriate HTML tags.
- This component is a function that takes components as its parameters and then returns a more complex component.

## Main Application

```jsx
import React from 'react';
import NovelBlog from './NovelBlog';
function App() {
  const novel = {
    title: 'Harry Potter',
    author: 'J. K. Rowling',
    description: 'A world full of wizards and magic',
    type: 'Fiction'
  };
  return (
    <div className="app">
      <NovelBlog
        title={novel.title}
        author={novel.author}
        description={novel.description}
        type={novel.type}
      />
    </div>
  );
}
export default App;
```

- The components are imported into the main app component.
- There, the app function is defined and the components are composed to create the front end.
- An instance of the novel component is created with the appropriate data for the title, author, description, and type components.

---

# 3. State Management in Function Components

## What is State Management?

- In React, you use states to manage data that can change over time within a component.
- A component's state refers to the condition of that component at a specific time.
- The state of an object holds information that influences its behavior and renders it based on that information.
- Before the introduction of hooks, React could not manage the state of function components.
- Now, function components have local state management capabilities.

### Hooks

- Hooks enable you to reuse code logic across components without changing the component hierarchy or introducing unnecessary nesting.
- They also make it easier to share and compose functionality across different components.


## The `useState` Hook

- `useState` is a commonly used hook.
- It allows you to add state management functionality to function components.
- It returns a stateful value using one variable and a function to update the value of that variable.

### Syntax

```jsx
const [stateName, setStateName] = useState(initialState);
```

Example:

```jsx
const [color, setColor] = useState("Yellow");
```

- You call the `useState` function and pass in the initial state as a parameter.
- You assign the return value to a `const` array variable.
- The array has two values: the `stateName` and the `stateName` prefixed with the keyword `set`.

| Token | Description |
| --- | --- |
| `stateName` | Stores the current state value. It represents the current state of the component. You can access it and update it as needed. |
| `setStateName` | The function provided by the `useState` hook to update the state value. When you call it, React re-renders the component with the updated state value, triggering any necessary UI updates. |
| `initialState` | The initial state value passed into `useState`. It initializes the `stateName` variable when the component is first rendered. |

### Array Destructuring

- The syntax uses array destructuring for the `const` variable.
- Array destructuring allows you to extract values from an array and assign them to individual variables.
- It simplifies your code when accessing array elements by avoiding repetitive indexing.
- Here, it extracts the two values from the array returned by `useState` and assigns them to `stateName` and `setStateName`, respectively.


## `useState` Example

```jsx
import React, { useState } from 'react'
const StateManagement = () => {
  const [name, setName] = useState('John');
  return (
    <>
      <h1>State Management using useState</h1>
      <p>The name is {name}</p>
    </>
  )
}
export default StateManagement
```

- Before the user selects the button, the interface displays "The name is John." After the button selection, it displays "The name is John Doe."
- The `StateManagement` component manages and displays the component's state with the `useState` hook.
- The component imports the necessary dependencies from the React package, including `React` and the `useState` hook.
- Inside the component function, a state variable `name` and a function `setName` (to update it) are declared using the `useState` hook.
- The initial value of the `name` state variable is set to `'John'`.
- `useState` returns an array with two elements: the current state value of `name` and the function `setName` to update that value.
- Array destructuring assigns these elements to variables.
- The component returns JSX elements encapsulated within a fragment.
- It includes an `h1` element displaying the title "State Management using useState", and a `p` element showing the current value of `name` using JSX interpolation.


## Updating State with `setName`

Say you initialize `name` to John and want to update it to John Doe when the user selects a button.

```jsx
const StateManagement = () => {
  const [name, setName] = useState('John');
  // State to track button click
  const [buttonClicked, setButtonClicked] = useState(false);
  const updatedName = () => {
    setName('John Doe');
    // Set buttonClicked to true after updating name
    setButtonClicked(true);
  };
  return (
    <>
      <h1>State Management using useState</h1>
      <p>The name is {name}</p>
      <button onClick={updatedName} disabled={buttonClicked}>Click to
        update name</button>
    </>
  );
}
```

- A `button` element is added to the JSX returned by the component.
- The button has an `onClick` event handler attached to it.
- When the user clicks the button, it calls the `updatedName` function, which calls the `setName` function with the argument `'John Doe'`.
- `setName` updates the `name` state variable to John Doe.
- After pressing the button, the component re-renders and displays the name "John Doe".
- After the button click, the button becomes disabled with the help of the `buttonClicked` `useState` variable.


## Show / Hide Example: `ToggleMessage`

```jsx
function ToggleMessage() {
  const [isVisible, setIsVisible] = useState(true);
  const toggleVisibility = () => {
    setIsVisible(!isVisible); // Toggle the value of 'isVisible'
  };
  return (
    <div>
      <h2>Toggle Message</h2>
      <button onClick={toggleVisibility}>
        {isVisible ? 'Hide Message' : 'Show Message'}
      </button>
      {isVisible && <p>This is a hidden message.</p>}
    </div>
  );
}
```

- The component can be used to show or hide a message.
- Inside the component, the `useState` hook declares a state variable `isVisible`, initialized to `true`. It represents the visibility state of the message.
- The function `toggleVisibility` toggles the value of `isVisible` when the user clicks a button.
- It negates the current value of `isVisible`, toggling between `true` and `false`.
- The JSX renders a `div` element containing an `h2` heading, a button, and a paragraph.
- The button has an `onClick` event handler that calls `toggleVisibility` when clicked.
- The button text changes dynamically based on the value of `isVisible`:
  - If `isVisible` is `true`, the button text displays "Hide Message".
  - Otherwise, it displays "Show Message".
- The paragraph is rendered conditionally based on the value of `isVisible`:
  - If `isVisible` is `true`, the UI shows the paragraph "This is a hidden message."
  - When the value is `false`, it remains hidden.

---

# 4. Function Component Lifecycle

## Functional Components and Lifecycle

- In React, functional components are the fundamental building blocks for creating user interfaces.
- Understanding the lifecycle of functional components is essential for managing the behavior and state of components throughout their existence.
- Functional components lack the traditional lifecycle methods found in class components.
- Developers can achieve similar functions using hooks such as `useState`, `useEffect`, and `useReducer`, among others.

### Four Phases of the Lifecycle

1. Mounting phase
2. Updating phase
3. Unmounting phase
4. Error handling phase


## 1. Mounting Phase

- React initializes the functional component, preparing it for rendering on the DOM.
- The important steps are: initialization, state initialization, and side effects.

| Step | Description |
| --- | --- |
| **Initialization** | React runs the function body of the functional component, setting up the initial structure and behavior of the component. |
| **State initialization** | React uses the `useState` hook to declare and initialize state variables within the component. These variables hold data that may change over time, triggering re-renders of the component when modified. |
| **Side effects** | React performs side effects such as data fetching, subscriptions, or DOM manipulation using the `useEffect` hook with an empty dependency array. This ensures the side effects execute only once after the initial render, optimizing performance and preventing unnecessary re-execution. |

### Example: Initialization and State Initialization

```jsx
import React, { useState, useEffect } from 'react';

function MyComponent() {
  // State initialization using useState hook
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>
    </div>
  );
}
```

- The `useState` hook creates a state variable called `count`, initialized to `0`.
- This state variable can be updated using the `setCount` function, triggering re-renders of the component whenever its value changes.

### Example: Side Effects

```jsx
useEffect(() => {
  fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => {
      setData(data);
    })
    .catch(error => console.error('Error fetching data:',
      error));
}, []);
```

- The `useEffect` hook fetches data from `https://api.example.com/data` when the component mounts.
- It then sets the retrieved data using `setData`.
- The empty dependency array ensures the effect runs only once after the initial render.


## 2. Updating Phase

- React responds to changes in the component state or props by re-invoking the function body of the component.
- This triggers a re-evaluation of the JavaScript XML (JSX), allowing React to determine the new UI to render.
- This phase involves responding to user actions and state modifications, ensuring your UI stays in sync with the underlying data.

### Example: Updating Phase

```jsx
import React, { useState } from 'react';

function MyComponent() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prevCount => prevCount + 1);
  };

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={increment}>Increment</button>
    </div>
  );
}
```

- In the functional component `MyComponent`, the `useState` hook initializes the `count` state variable to `0`.
- On clicking the button, the `increment` function is invoked, updating the `count` state by incrementing its previous value by one using `setCount`.
- This triggers a re-render of the component, displaying the updated count value on the screen.


## 3. Unmounting Phase

- React executes cleanup operations when removing a component from the DOM.
- The component itself cleans up event listeners, subscriptions, timers, or any other resources it created during its lifecycle.

### Example: Unmounting Phase

```jsx
import React, { useState, useEffect } from 'react';

function MyComponent() {
  useEffect(() => {
    const timer = setInterval(() => {
      console.log('Interval tick');
    }, 1000);

    return () => {
      clearInterval(timer); // Cleanup interval on unmount
    };
  }, []);

  return (
    <div>
      <h1>Component with Interval</h1>
    </div>
  );
}
```

- The `setInterval` function within `useEffect` sets up an interval timer.
- The timer executes a callback every 1000 milliseconds, logging "Interval tick" to the console.
- The component returns a cleanup function from the `useEffect` hook to ensure proper cleanup and prevent memory leaks.
- The cleanup function uses `clearInterval` to clear the interval timer when the component unmounts, freeing up the resources associated with it.
- This ensures the timer's resources are released when the component is removed from the DOM, preventing potential issues or memory leaks.


## 4. Error Handling Phase

- If an error occurs during rendering or within a child component's lifecycle method, React handles it by routing it to the nearest **error boundary**.
- This is the final phase of the functional component's lifecycle.
- Error boundaries are special components in React that catch errors during the rendering phase or lifecycle methods of their child components.
- Instead of crashing the entire application, error boundaries display a fallback UI.
- This prevents the error from propagating further up the component tree and keeps the rest of the application functional despite the error in a specific component.

---

# 5. Testing React Components

## Why Test from the User's Perspective?

- Analogy: with a self-driving car, you don't pop up the hood to inspect the engine. You take it for a drive and see how it responds to real-world conditions.
- Similarly, modern React testing focuses on user experience, interactions, loading states, and asynchronous updates rather than internal mechanics.

### React's New Features

- Concurrent rendering
- Automatic batching
- Transitions
- Improved suspense

These features enhance user experience but change testing practices.

- Tests should focus on user-facing behavior, simulating real interactions, and validating UI outcomes, not internal implementation or lifecycle methods.
- Modern tools like **React Testing Library (RTL)** and **Jest** are recommended, while libraries like **Enzyme** are deprecated.


## Why Testing Changed in React

React's new concurrent renderer allows React to pause, resume, or batch updates for better performance. This implies three key points:

1. Updates are not always synchronous.
2. The Document Object Model (DOM) might not reflect changes immediately after a state update.
3. Tests that assume synchronous rendering can fail or behave inconsistently.

> Modern testing in React focuses on waiting for UI updates rather than checking the DOM immediately after interactions.


## Goals of Testing in React

| Goal | Description |
| --- | --- |
| **Validate user behavior, not implementation details** | Test how the component responds to inputs, clicks, or network responses. |
| **Handle asynchronous rendering safely** | React may batch or defer state updates, so tests should use asynchronous query methods like `findBy` or utilities like `waitFor`. |
| **Simulate real-world usage** | Use libraries that mimic how users interact with the browser, such as `@testing-library/user-event`. |
| **Ensure components behave correctly under concurrency** | Components using `useTransition`, suspense, or data fetching should be tested for both loading and final states. |


## Recommended Testing Libraries

### React Testing Library (RTL)

- The standard for testing React components.
- Emphasizes user experience over internal logic.
- Automatically handles `act` calls and works seamlessly with concurrent rendering.
- Promotes readable tests.
- Offers async queries like `findBy` and `waitFor`, plus role-based queries that mimic real-user interactions.

### Jest

- The most popular test runner and assertion library for React.
- Offers a complete testing environment with mocking, snapshots, and setup hooks.
- Integrates seamlessly with React Testing Library.
- Supports mock timers and network request mocking.
- Actively maintained for full React compatibility.

### `@testing-library/jest-dom`

- Adds custom DOM matchers to Jest for better assertions.
- Example matchers: `toBeInTheDocument`, `toHaveTextContent`, `toBeVisible`.
- Actively used and maintained, and fully compatible with React.

### `@testing-library/user-event`

- Provides realistic user interactions such as typing, clicking, and selecting text.
- Strongly recommended for testing user behavior in React.

### Mock Service Worker (MSW)

- Mocks API calls at the network level, simulating real requests without manually mocking Fetch or Axios.
- Ensures components using suspense or async data work correctly.
- The preferred tool for API mocking in React.

### Vitest

- Offers hot reload and seamless integration with React Testing Library.
- Recommended for Vite-based projects.


## Deprecated Testing Tools

### Enzyme

- Relies on React's internal APIs that changed with concurrent rendering.
- No official adapter for React was released.
- Fails to support the new root API.


## Testing Best Practices

| Best practice | Description |
| --- | --- |
| **Test from the user's perspective** | Focus on visible output and behavior, not on internal state or function calls. |
| **Use asynchronous utilities** | Replace `getBy` with `findBy` when dealing with data fetching, transitions, or suspense. Use `waitFor` to check for updates after asynchronous events. |
| **Avoid testing implementation details** | Don't test private methods or state variables. Test how the component behaves after interactions. |
| **Simulate real user behavior** | Use `user-event` for realistic interactions like typing, clicking, or tab navigation. |
| **Handle suspense and lazy loading** | Test both the fallback (loading) state and the resolved UI after lazy components load. |
| **Use MSW for APIs** | MSW gives more reliable API simulations than manually mocking `fetch`. |
| **Keep tests deterministic** | Ensure tests do not depend on real network requests or timeouts. |
| **Use E2E tools for full integration** | For complex flows involving multiple components, use Cypress or Playwright to validate behavior in a real browser environment. |
