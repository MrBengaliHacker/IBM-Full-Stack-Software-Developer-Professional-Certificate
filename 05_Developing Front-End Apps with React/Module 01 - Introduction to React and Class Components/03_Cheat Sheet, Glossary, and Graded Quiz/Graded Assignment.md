# 📝 Module 1 Graded Quiz: Introduction to React and Class Components

### 1. Which of the following describes JSX?

- **A.** An add-on for JavaScript
- **B.** An error object
- **C.** JavaScript XML, a syntax extension for JavaScript
- **D.** A JavaScript library

✅ **Correct Answer:** **C. JavaScript XML, a syntax extension for JavaScript**

---

### 2. What tool quickly sets up a new React project with current features like fast refresh and current module replacement?

- **A.** CRA
- **B.** Webpack
- **C.** Babel
- **D.** Vite

✅ **Correct Answer:** **D. Vite**

---

### 3. Which describes "one-way binding" in React?

- **A.** Data can only flow from parent components to child components.
- **B.** Data can only flow from child components to parent components.
- **C.** Data can flow both ways between components.
- **D.** Data can't flow between components.

✅ **Correct Answer:** **A. Data can only flow from parent components to child components.**

---

### 4. What role does a Virtual DOM have in React?

- **A.** It changes just the parts of the DOM that need updating.
- **B.** It provides each React component its own DOM.
- **C.** It lets React components directly change the DOM.
- **D.** It replaces the browser's native DOM with a virtual copy.

✅ **Correct Answer:** **A. It changes just the parts of the DOM that need updating.**

---

### 5. How does React send data from one class component to another?

- **A.** By adding data from outside files
- **B.** By using hooks
- **C.** By using global variables
- **D.** By using props

✅ **Correct Answer:** **D. By using props**

---

### 6. In addition to componentDidMount(), which method does React invoke to mount a class component?

- **A.** getDerivedStateFromProps()
- **B.** componentWillMount()
- **C.** componentDidUpdate()
- **D.** componentWillUnmount()

✅ **Correct Answer:** **B. componentWillMount()**

> **Course note:** the Class Component Lifecycle lecture lists `componentWillMount` as a mount method, but it is deprecated in current React. The Passing Data lecture lists `getDerivedStateFromProps` as the second mounting method (after `constructor`).
---

### 7. Which method does React call when updating props to reflect that update in the component's state?

- **A.** componentDidUpdate()
- **B.** getDerivedStateFromProps()
- **C.** getSnapshotBeforeUpdate()
- **D.** render()

✅ **Correct Answer:** **B. getDerivedStateFromProps()**

---

### 8. What happens in React when you attempt to change a state object directly?

- **A.** It issues a warning but doesn't change anything in the application.
- **B.** It changes the state and re-renders the component.
- **C.** It doesn't change the state or cause a re-render.
- **D.** Issues an error, and the application stops.

✅ **Correct Answer:** **C. It doesn't change the state or cause a re-render.**

---

### 9. Which type of syntax does React use to update how the UI should behave when data or states change?

- **A.** Imperative
- **B.** Declarative
- **C.** JSX
- **D.** HTML

✅ **Correct Answer:** **B. Declarative**

---

### 10. Which of the following shows JSX syntax?

- **A.**

  ```jsx
  const MyComponent = () => {
    return (
      <>
        <h1>Hello, World!</h1>
        <p>This is a JSX component.</p>
      </>
    );
  }
  ```

- **B.**

  ```jsx
  const MyComponent = () => {
    return (
      <h1>Hello, World!</h1>
      <p>This is a JSX component.</p>
    )
  };
  ```

- **C.**

  ```jsx
  const MyComponent = () => {
    <h1>Hello, World!</h1>
    <p>This is a JSX component.</p>
  };
  ```

- **D.**

  ```jsx
  const MyComponent = () => {
    <>
      <h1>Hello, World!</h1>
      <p>This is a JSX component.</p>
    </>
  };
  ```

✅ **Correct Answer:** **A.**