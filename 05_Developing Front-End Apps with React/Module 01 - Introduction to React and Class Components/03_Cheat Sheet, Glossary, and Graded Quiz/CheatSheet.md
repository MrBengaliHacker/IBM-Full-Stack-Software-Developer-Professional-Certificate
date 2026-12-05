# Cheat Sheet: Introduction to React and Class Components

| Topic | Description |
| --- | --- |
| Vite tool | Creates React projects with the latest version |
| JSX with fragments | Multiple tags inside one parent, using empty tags `<></>` |
| JSX with parent tag | Multiple tags inside one parent, using a tag like `div` |
| Class component | Extends `Component` and has a `render` method |
| State management | Managed with `this.state` in the constructor |
| Access state data | Put the variable name inside `{}` |
| Props in class component | Sent from the parent as attributes on the child component |
| Access props in child | Use `this.props.variable_name` |
| Event handling | Define a function before `render` and call it with `onClick` |

---

## Vite Tool

Used to create React projects with the latest version.

```bash
npm create vite@latest
```

---

## JSX Syntax with Fragments

JSX allows multiple tags only inside a single parent tag. For this, you can use empty tags, also known as fragments `<></>`.

```jsx
<>
  <h1>This is a heading tag</h1>
</>
```

---

## JSX Syntax with Parent Tag

JSX allows multiple tags only inside a single parent tag. For this, you can use a tag like `div`.

```jsx
<div>
  <h1>This is a heading tag</h1>
</div>
```

---

## Class Component

A class component extends the `Component` class and has a `render` method.

```jsx
import React, { Component } from 'react'

export default class Extra extends Component {
  render() {
    return (
      <>
        <p>This is class component</p>
      </>
    )
  }
}
```

---

## State Management in Class Component

State can be managed using `this.state` within the constructor of the class component.

```jsx
import React, { Component } from 'react'

export default class Extra extends Component {
  constructor() {
    super();
    this.state = {
      count: 0
    }
  }
  render() {
    return (
      <>
        <p>This is paragraph</p>
      </>
    )
  }
}
```

---

## Access Data of State Management within Class Component

Data can be accessed by putting the variable name declared in state inside `{}`.

```jsx
import React, { Component } from 'react'

export default class Extra extends Component {
  constructor() {
    super();
    this.state = {
      count: 0
    }
  }
  render() {
    return (
      <>
        <p>the count is {this.state.count}</p>
      </>
    )
  }
}
```

---

## Props in Class Component

Props can be sent from the parent component as attributes along with the child component.

```jsx
import React, { Component } from 'react'
import ChildComponent from './ChildComponent'

export default class App extends Component {
  constructor() {
    super()
    this.state = {
      title: "Manager"
    }
  }
  render() {
    return (
      <>
        <Extra title={this.state.title}/>
      </>
    )
  }
}
```

---

## Access Props within Child Class Component

Props can be accessed easily within the child class component using `this.props.variable_name`.

```jsx
import React, { Component } from 'react'

export default class Extra extends Component {
  constructor(props) {
    super();
    this.state = {
      count: 0
    }
  }
  render() {
    return (
      <>
        <p>The count value is {this.props.title}</p>
      </>
    )
  }
}
```

---

## Event Handling in Class Component

Events such as click events are handled by defining a function before the `render` method.

```jsx
import React, { Component } from 'react';

class MyComponent extends Component {
  handleClick() {
    alert('Button clicked!');
  }
  render() {
    return (
      <div>
        <h1>Event Handling in Class Component</h1>
        <button onClick={this.handleClick}>Click Me</button>
      </div>
    );
  }
}

export default MyComponent;
```