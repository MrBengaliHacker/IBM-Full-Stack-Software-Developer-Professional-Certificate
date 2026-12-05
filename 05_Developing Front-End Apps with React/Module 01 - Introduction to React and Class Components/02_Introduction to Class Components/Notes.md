# 1. Introduction to Components

## What are React Components?

- React applications are created with **modular chunks of code** called **components**.
- Components are the **building blocks** of React applications.
- They make building complex user interfaces easier by breaking the UI down into individual pieces.
- These pieces are then merged into a parent component that forms what the user sees and interacts with.

## Features of React Components

- Components let you break up the user interface into separate elements, which can be reused and handled independently.
- A React component takes optional input and returns a React object, which is rendered on the screen.
- A React component renders pieces of the web page.
- The component's code is developed so it knows how to behave and update when the user interacts with it.
- This modification of the component is called a **state change**.
- Events, such as selecting a button, are managed with the component state.

### Three Aspects of a Component

A component is composed of three aspects:

1. **Properties:** Used to store and pass data from a parent to a child component.
2. **Events:** Manage the document object model (DOM) as a result of the user's interaction with the system.
3. **State:** Used to update the UI.

## Types of Components

React has three types of components:

1. Functional
2. Class
3. Higher-order

### Functional Components

- Written like JavaScript functions.
- They can take arguments and return JSX.
- Before React version 16.8, functional components were stateless.
- With the introduction of **hooks** in version 16.8, function components can now be used with states.
- Developers generally prefer function components now because they are relatively easy to read and test.
- Example: a simple functional component in which the function `Democomponent` returns the phrase "Welcome Message!" as JSX.

```jsx
const Democomponent = () =>
{
  return <h1>Welcome Message!</h1>;
}
```

### Class Components

- Created using JavaScript ES6 classes.
- Data can be passed from one class component to another class component.
- They use the main React functions such as state, props, and lifecycle methods.
- After the introduction of hooks in version 16.8, developers tend to prefer functional components over class components because class components are more complex.

### Higher-Order Components (HOC)

- Allow you to reuse component logic.
- Components can be composed together by taking a component as an argument to another component.
- The HOC renders the parameter component along with additional features.

---

# 2. Working with React Class Components: Props and Event Handling

## Class Components

- A class component in React is a JavaScript class that extends `React.Component` from the React library.
- Class components were the primary way of defining components in React before the introduction of hooks.
- They encapsulate UI components and their behavior into reusable building blocks.
- They are defined using ES6 class syntax.
- They manage state, handle lifecycle events, and define component methods within the class.


## Basic Class Component Example

```jsx
import React, { Component } from 'react';

class MyComponent extends Component {
  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
      </div>
    );
  }
}

export default MyComponent;
```

### Explanation

1. **Import statement:** `import React, { Component } from 'react'`
   - Imports React and the `Component` class from the React package.
   - React is the core library for building UI components in React applications.
   - `Component` is a base class from which React class components are created.
2. **Class declaration:** `class MyComponent extends Component`
   - `MyComponent` is now a React class component.
   - It inherits all the functionality provided by the `Component` class.
3. **`render` method**
   - Required in every class component.
   - Responsible for returning the JSX (React elements) that represent the UI of the component.
   - In the example, it returns a `div` containing an `h1` element with the text "Hello, world!".
   - JSX allows you to write HTML-like syntax directly within JavaScript code.
4. **Export statement:** `export default MyComponent`
   - Exports the `MyComponent` class as the default export from the file.
   - Allows other files in the project to import and use it with `import MyComponent from './MyComponent'`.


## State Management

- State is a crucial aspect of React class components.
- State represents the data the component needs to render and respond to user interactions.
- State is initialized in the constructor using `this.state`.
- State is updated using `this.setState`.

### Example:
```jsx
import React, { Component } from 'react';

class EmployeeDetails extends Component {
  constructor(props) {
    super(props);

    this.state = {
      emp_id: '',
      emp_email: ''
    };
  }

  handleInputChange = (event) => {
    const { name, value } = event.target;

    this.setState({ [name]: value });
  };

  // EmployeeDetails component
  render() {
    const { emp_id, emp_email } = this.state;

    return (
      <div className="EmployeeDetails">
        <input
          type="text"
          name="emp_id"
          value={emp_id}
          onChange={this.handleInputChange}
          placeholder="Enter Employee Id"
        />
        <input
          type="email"
          name="emp_email"
          value={emp_email}
          onChange={this.handleInputChange}
          placeholder="Enter Employee Email"
        />
        <button
          onClick={() =>
            alert(`Employee ID: ${emp_id}, Email: ${emp_email}`)
          }
        >
          Show Details
        </button>
      </div>
    );
  }
}

export default EmployeeDetails;
```
### Explanation

- The class `EmployeeDetails` extends the `Component` class provided by React.
- **Constructor:** initializes state with two properties, `emp_id` and `emp_email`, both set to empty strings. These are the initial values for the input fields where users enter their employee ID and email.
- **`handleInputChange` method:** handles changes in the input fields and is triggered whenever a change event occurs.
  - It extracts the `name` and `value` from the event target input field.
  - `name` corresponds to the state property to be updated (`emp_id` or `emp_email`).
  - `value` corresponds to the new value entered by the user.
  - It updates the state by calling `this.setState` with an object containing the updated property and its new value.
  - React automatically merges this object with the current state, updating only the specified property while keeping the other properties unchanged.
- **`render` method:** renders the component based on its current state.
  - It dynamically binds the `value` attribute of the input fields to the corresponding state properties, `emp_id` and `emp_email`.
  - This ensures the input fields display the current values stored in the component state.
  - As the user interacts with the input fields, the displayed values update in real time as the state changes.
- **Show Details button:** when clicked, an alert is triggered that displays the current values of `emp_id` and `emp_email`.
  - The alert directly accesses the state properties to display their values.
  - Since React manages the state, the displayed values are always up to date with the current state.

## Props in Class Components

- Props (properties) send data from parent to child components.
- The child component receives the data from the parent component and can use it.
- Props received by the child component are **read-only and unchangeable**.
- Props can also pass methods or functions from parent to child components.

### Example: `OrganizationDetails` (parent) and `EmployeeDetails` (child)

#### Props in parent class component

```jsx
import React from 'react';
import EmployeeDetails from './EmployeeDetails';

function OrganizationDetails() {
  let employee_designation = 'Project Manager';

  return (
    <>
      <EmployeeDetails
        employee_designation={employee_designation}
      />
    </>
  );
}

export default OrganizationDetails;
```
- The parent component is `OrganizationDetails.jsx`.
- Within the JSX, the prop `employee_designation` is declared and passed to the `EmployeeDetails` component as an attribute.
- The value of the prop is "Project Manager".

#### Accessing props in the child class

```jsx
class EmployeeDetails extends Component {
  // Constructor() and handleInputChange() methods here

  render() {
    const { emp_id, emp_email } = this.state;
    const { employee_designation } = this.props;

    return (
      <div className="EmployeeDetails">

        <input
          type="text"
          name="emp_id"
          value={emp_id}
          onChange={this.handleInputChange}
          placeholder="Enter Employee Id"
        />

        <input
          type="email"
          name="emp_email"
          value={emp_email}
          onChange={this.handleInputChange}
          placeholder="Enter Employee Email"
        />

        <button
          onClick={() =>
            alert(`Employee ID: ${emp_id}, Email: ${emp_email}, Designation: ${employee_designation}`)
          }
        >
          Show Details
        </button>

      </div>
    );
  }
}

export default EmployeeDetails;
```

- The child class `EmployeeDetails` accesses `employee_designation` by destructuring it from `this.props` in the `render` method.
- This lets the child class access the prop passed from its parent, `OrganizationDetails`.
- In the JSX, `employee_designation` is concatenated with the other values, `emp_id` and `emp_email`.
- When the Show Details button is clicked, an alert displays the values of `emp_id`, `emp_email`, and `employee_designation`.

## Event Handling

- Event handling in React is responding to user interactions such as clicks, mouseover, mouseout, form submissions, and so on, within a React application.
- In the example above, event handling is done using the `onClick` property in JSX.
  - An arrow function is called when the Show Details button is clicked.
  - The arrow function uses the values of `emp_id`, `emp_email`, and `employee_designation` to create a warning message using template literals.
  - This code runs when the `onClick` attribute is set, showing the user an alert message.
- This approach lets you handle events directly in the JSX code, making it easier to add user interactions to React components.

---

# 3. Introduction to States

## States

- States allow you to change data in an application.
- In class components, the state object includes key-value pairs that specify the different types of data you want to track in the application.
- React class components have a built-in state object.
- You can store property values that belong to the component in the state object.
- A change in the state object **re-renders** the component.

### Types of State

React components have two types of state in an application:

| Type | Description | Example from the lecture |
| --- | --- | --- |
| **Local state** | Lives in a single component and cannot be accessed by other components | A component that shows and hides information |
| **Shared state** | Can be accessed and changed by more than one component | A list of orders in an ordering application |

### What is a Class Component State?

- A class component state is a plain JavaScript object used by React to represent information about the component's current situation.
- The heart of every React component is its state.
- States determine how a component renders and behaves.
- A state allows you to create dynamic and interactive components.
- In class components, the state is an instance of the component class with a set of observable properties.
- These properties control the behavior of the component.
- You manage and preserve the state in the React component.
- In other words, you control the state of a component with an object that contains information that may change over the component's lifecycle.
- If your component changes or needs to change during user interaction, you use its state.

### Tracking Changes with State

- A state allows you to track the change in the component.
- This includes updates to forms, buttons, and timers.
- Example: a simple application with a button and a counter.
  - When the user presses the button, the counter variable increases by one.
  - As the count changes, you hold that value in the state.

### State Example

```jsx
class TestComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      id: 1, name: "John", age: 28
    };
  }
  render() {
    return (
      <div>
        <p>{this.state.name}</p> <p>{this.state.age}</p>
      </div>
    );
  }
}
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<TestComponent />)
```

- This code creates a test component that contains the state with attributes such as `id`, `name`, and `age`.
- The component's `render` function returns the state attributes `name` and `age`.

## Props

- Props is short for **properties**.
- You use props to pass data between components.
- Data between components in React flows from parent to child only.
- Props are read-only.
- Prop objects store the value of attributes of a tag and work like HTML attributes.
- They behave like arguments to functions that you can pass from one component to another.
- Props are **immutable** and cannot be modified from inside the component.
- If a variable gets modified during a process, it should belong to the component's state.
- You can also use props to allow child components to access methods defined in the parent component.
- You should manage the state in the parent component.
- The child component does not have a state of its own.

### Props Example

```jsx
class TestComponent extends React.Component {
  render() {
    return <div> Hi {this.props.name} </div>
  }
}

//passing the props as examples to the test component
<TestComponent name='John'/>
<TestComponent name='Jill'/>
```

- This code creates a class named `TestComponent` that extends the React component.
- It renders props that accept the `name` attribute.
- Props are then passed to the test component with different names, like John and Jill.

## State vs. Props

- You cannot access or modify the state of a component outside of the component.
- Props make components reusable by allowing a child to receive data from its parent.
- Components create and manage their own data with their state, whereas they receive data from outside with props.
- You use state to manage data and props to pass data between components.
- You can modify state data within the component, but cannot access it outside of the component.
- Data from props is read-only. You cannot modify it using another component.
- You can modify state using the `setState()` method, whereas props can only be passed from a parent component to a child in a unidirectional flow.

| State | Props |
| --- | --- |
| Cannot access or modify data from outside | Receives data from parent in form of props |
| Components create and manage their own state data | Receives data from outside using props |
| Used to manage data | Used to pass data |
| Can modify its own data from within the component | Read-only data |
| Modify with `setState()` method | Unidirectional flow from parent to child |

---

# 4. Class Component Lifecycle

## Component Lifecycle

- React class components have lifecycles, meaning they go through three phases over their lifetime.
- During each phase, React provides lifecycle methods you can access.
- The component lifecycle refers to the component's relationship with the DOM.
- The lifecycle starts when components are created and mounted on the DOM.
- Once mounted, React updates the DOM according to the component logic.
- The components die when the system unmounts them from the DOM.
- React automatically calls the responsible method according to its phase.
- Although React invokes these methods automatically, you can manipulate them to gain more control over component behavior.

## Phases of the Lifecycle

A component's lifecycle has three main phases:

1. Mounting
2. Updating
3. Unmounting

| Phase | Description |
| --- | --- |
| **Mounting** | The object is instantiated using the component class constructor and assigned a default state |
| **Updating** | The state and props of the component change due to user events. Changes can also occur within the component due to a change in the back end. The component re-renders in this phase |
| **Unmounting** | The component is removed from the page |


## Mounting Phase

- Methods used when the component mounts:
  - `componentWillMount()`
  - `componentDidMount()`
- The `render` method is also called for the first time.

| Method | When it is invoked |
| --- | --- |
| `componentWillMount()` | Prior to the first execution of the `render` function |
| `componentDidMount()` | Right after the `render` function executes for the first time |

## Updating Phase

Methods specific to the update phase:

1. `getDerivedStateFromProps()`
2. `getSnapshotBeforeUpdate()`
3. `componentDidUpdate()`

| Method | Purpose |
| --- | --- |
| `getDerivedStateFromProps()` | Used if you have updated props and want to reflect that in the component state |
| `getSnapshotBeforeUpdate()` | Gives you access to the component's previous props and state before updating |
| `componentDidUpdate()` | The last method invoked in this phase. Allows you to create side effects, such as sending network requests or calling the `this.setState` method |

- The `render()` method is also called in this phase, but it does not exclusively belong to it.
- In this phase, `render` updates the component in the UI.

## Unmounting Phase

- Has only one lifecycle method: `componentWillUnmount()`.
- The system invokes this method before removing the component from the page, denoting the end of its lifecycle.
- It performs necessary cleanup, such as canceling network requests or removing listeners.

---

# 5. Passing Data and States between Components

## Component Lifecycle

Each React component has three phases in its lifecycle:

| Phase | Description |
| --- | --- |
| **Mounting** | When the component is first created |
| **Updating** | When the component is rendered on a change of state or properties (props) |
| **Unmounting** | When the component is removed from the document object model (DOM) |


## Mounting

Four methods are called in this order:

1. `constructor`
2. `getDerivedStateFromProps()`
3. `render()`
4. `componentDidMount()`

| Method | Description |
| --- | --- |
| `constructor` | Constructs the object. It may call the superconstructor with the props object if any specific props are being set. |
| `getDerivedStateFromProps` | Used only when the state depends on changes to props. |
| `render` | Mandatory in a React component. Makes the component appear. It must return a DOM element, and it can return only one root element, which may or may not have many nested child elements. |
| `componentDidMount` | Invoked immediately after a component is mounted or inserted into the DOM tree. |

### Mounting Example

```jsx
import React from 'react';

class App extends React.Component {
  constructor(props) {
    super(props)
    console.log("Inside the constructor")
  }

  componentDidMount = () => {
    console.log("Inside component did mount")
  }

  render() {
    console.log("Inside render method")
    return (
      <div> The component is rendered </div>
    )
  }
}

export default App;
```

- When the `App` component is created, the constructor is invoked first.
- The constructor first calls `super` and then logs to the console.
- Then the `render` method is invoked. It logs to the console and then renders the component.
- Lastly, the `componentDidMount` method is invoked.
- You can see this order in the console logs of the rendered page.


## Updating

Five methods are called in this order:

1. `getDerivedStateFromProps()`
2. `shouldComponentUpdate()`
3. `render()`
4. `getSnapshotBeforeUpdate()`
5. `componentDidUpdate()`

| Method | Description |
| --- | --- |
| `getDerivedStateFromProps` | Used only when the state depends on changes to props. |
| `shouldComponentUpdate` | Returns `true` by default. Called every time there is a change in state, to check if the component should update. It is not called during the initial creation of the component. Make it return `false` only if you do not want to render the changes in state. |
| `render` | The same `render` method used in mounting, but here it updates the component. |
| `getSnapshotBeforeUpdate` | Invoked just before the changes are rendered. It helps keep track of what has changed. Any value it returns is passed as a parameter to `componentDidUpdate`. |
| `componentDidUpdate` | Invoked immediately after updating occurs. |

### Updating Example

```jsx
class App extends React.Component {
  state = {counter: 0};
  incrementCounter = () => this.setState
  ({counter: this.state.counter+1});

  shouldComponentUpdate() {
    console.log("Inside shouldComponentUpdate")
    return true;
  }

  getSnapshotBeforeUpdate(prevProps, prevState) {
    console.log("Inside getSnapshotBeforeUpdate");
    console.log("Prev counter is"+prevState.counter);
    console.log("New counter is"+this.state.counter);
    return prevState.counter;
  }

  componentDidUpdate() {
    console.log("Inside componentDidUpdate")
  }

  render() {
    console.log("Inside render")
    return (
      <div>
        <button onClick={this.incrementCounter}>Click Me!</button>
        {this.state.counter}
      </div>
    );
  }
}
```

- The `App` component has a click counter maintained as the state.
- On click of the button, `incrementCounter` is invoked, increasing the counter state by one.
- Every time the state changes, the component is re-rendered, but this can be controlled.
- `shouldComponentUpdate` returns `true` by default. It is rarely overridden, meaning its behavior is rarely changed. It usually inherits from the superclass and returns `true`.
- The `render` method logs to the console and then renders the component.
- Lastly, `componentDidUpdate` is invoked.
- You can see this order in the console logs of the rendered page.


## Unmounting

- When a component is unmounted or removed from the DOM tree, the `componentWillUnmount()` method is called.

### Unmounting Example

```jsx
class AppInner extends React.Component {
  componentWillUnmount() {
    console.log("This component will unmount");
  }

  render() {
    return <div>Inner component</div>;
  }
}

class App extends React.Component {
  state = { innerComponent: <AppInner /> };

  componentDidMount() {
    setTimeout(() => {
      this.setState({ innerComponent: <div>unmounted</div> });
    }, 5000);
  }

  render() {
    console.log("Inside render");
    return (
      <div>
        {this.state.innerComponent}
      </div>
    );
  }
}
```

- There are two components, `AppInner` and `App`.
- `AppInner` is rendered inside `App` with a state.
- `componentDidMount` of the `App` component's mounting phase is handled, and a timer for five seconds is started.
- After five seconds, a callback is invoked. It changes the state of the inner component to a `div` element instead of the `AppInner` component, which removes (unmounts) the component.
- Then `componentWillUnmount` of `AppInner` is called.
- You can see this order in the console logs of the rendered page.


## Passing Data between Components

There are three types of relationships between components:

| Relationship | How data is passed |
| --- | --- |
| Parent to child | Using props |
| Child to parent | Using callbacks |
| Between siblings | Using Redux |

### Passing Data from Parent to Child

```jsx
class AppInner extends React.Component {
  constructor(props) {
    super(props)
  }

  render() {
    const txtStyle = { color: this.props.color }
    return (
      <span style={txtStyle}>{this.props.name}</span>
    )
  }
}
```

```jsx
class App extends React.Component {
  state = { childColor: "green", name: "John" }

  changeColor = () => {
    const newColor = document.getElementById("colorbox").value;
    this.setState({ childColor: newColor });
  }

  changeName = () => {
    const newName = document.getElementById("namebox").value;
    this.setState({ name: newName });
  }

  render() {
    console.log("Inside render");
    return (
      <div>
        Color <input type="text" onChange={this.changeColor}
          id="colorbox" /> <br />
        Name <input type="text" onChange={this.changeName}
          id="namebox" />
        <AppInner color={this.state.childColor}
          name={this.state.name} />
      </div>
    );
  }
}
```

- There are two classes, `AppInner` and `App`.
- The `App` component contains the `AppInner` component. `App` is the parent and `AppInner` is the child.
- `App` sets the properties `color` and `name` for `AppInner`.
- The data is passed to the child every time a new value is entered in the input boxes in the parent.
- When the component loads in the browser, you see the default name John and color green.
- When the values of color and name are changed in the parent component, they are passed to the child component, which is re-rendered.

### Passing Data from Child to Parent

- You pass a callback to the child as a property, and then, through the callback, pass data to the parent.
- A callback is a normal method, but it is called at a later time when a condition is met.

**Parent**

```jsx
class App extends React.Component {
  state = { message: "" }

  func1 = (childData) => {
    this.setState({message: childData})
  }

  render() {
    return (
      <div>
        <AppInner parentCallback={this.func1}/>
        <p> {this.state.message} </p>
      </div>
    );
  }
}
```

**Child**

```jsx
class AppInner extends React.Component {
  sendData = () => {
    setInterval(() => {
      const currTime = Date();
      this.props.parentCallback(currTime);
    }, 1000);
  }

  componentDidMount() {
    this.sendData();
  }

  render() {
    return <div></div>
  }
}
```

- `App` is the parent component, which contains the child component `AppInner`.
- In the parent, the callback `func1` is passed as a property to the child.
- `func1` is a parent component function that takes a string argument.
- On `componentDidMount` of `AppInner`, the `sendData` method is invoked.
- This method invokes `setInterval` at a one-second interval.
- `setInterval` takes a callback as the first parameter and the interval in which the callback should be invoked as the second parameter.
- Every one second, the current time is obtained and the method set as `parentCallback` is invoked, passing the time.
- The method set as `parentCallback` is the parent class method, which sets the state of the parent component, thereby re-rendering it.
- You can see the current time being passed from the child to the parent through the callback. The parent is re-rendered every second.
