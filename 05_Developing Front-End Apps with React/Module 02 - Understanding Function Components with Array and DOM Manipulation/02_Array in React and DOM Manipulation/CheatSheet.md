# CheatSheet: Understanding Function Components with Array and DOM Manipulation

| Topic | Description |
| --- | --- |
| Function component with `function` keyword | Starts with the `function` keyword and the component name, and includes HTML tags within `return`. Exports the component name by default |
| Function component with arrow function | Starts with a variable type and the component name, and includes HTML tags within `return`. Exports the component name by default |
| Props in function component | Sent from the parent component as an attribute along with the child component |
| Access props in child | Use `props.variable_name` within the child function component |
| Event handling | Declare a function before the `return` of the function component and call it from the event |
| State management | Done easily with the `useState()` hook |
| Array declaration | Declared in square brackets |
| Stateful array | Declared using `useState` |
| Dynamically constructed arrays | Constructed dynamically based on application logic or received data |
| Array `map()` method | Iterates over each element of an array and returns a new array of React elements |
| `for...of` loop | Iterates over the elements of an array |
| Rendering a list of items | Map over an array and return a JSX element for each item |
| Adding and removing items in array | Use state and React's `setState` method |
| Conditional rendering using ternary operator | Conditionally render components based on the content of an array |
| Inline style in React | Applied as an attribute within the tag, inside double curly braces |
| Style using object | Applied as an object, like inline style |

---

## Function Component with `function` Keyword

```jsx
import React from 'react'
function Extra() {
  return (
    <>
      <p>This is paragraph</p>
    </>
  )
}
export default Extra
```

---

## Function Component with Arrow Function

```jsx
import React from 'react'
const Extra = () => {
  return (
    <div>Extra</div>
  )
}
export default Extra
```

---

## Props in Function Component

```jsx
import React from 'react'
import ChildComponent from './ChildComponent'
function ParentComponent() {
  let title = 'Project Manager';
  return (
    <>
      <ChildComponent title={title}/>
    </>
  )
}
export default ParentComponent
```

---

## Access Props within Child Function Component

```jsx
import React from 'react'
const ChildComponent = (props) => {
  return (
    <>
      <p>The title is {props.title}</p>
    </>
  )
}
export default ChildComponent
```

---

## Event Handling in Function Component

```jsx
import React from 'react'
const Extra = (props) => {
  function show() {
    console.log('Show function');
  }
  return (
    <>
      <p>The title is {props.title}</p>
      <button onClick={() => show()}>Click Here</button>
    </>
  )
}
export default Extra
```

---

## State Management in Function Component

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

---

## Array Declaration

```js
const names = ['Alice', 'Bob', 'Charlie'];
```

---

## Stateful Array

```js
const [todos, setTodos] = useState(['Learn React', 'Build Project']);
```

---

## Dynamically Constructed Arrays

```js
const numbers = [];
for (let i = 0; i < 10; i++) {
  numbers.push(i);
}
```

---

## Array `map()` Method

```jsx
const items = ['Apple', 'Banana', 'Orange'];
const itemList = items.map((item, index) =>
  <li key={index}>{item}</li>);
return <ul>{itemList}</ul>;
```

---

## `for...of` Loop

```js
const items = ['Apple', 'Banana', 'Orange'];
for (const item of items) {
  console.log(item);
}
```

---

## Rendering a List of Items

```jsx
import React from 'react';
function ArrayComponent() {
  const items = ['Autumn', 'Spring', 'Summer', 'Winter'];
  return (
    <div>
      <h1>Seasons Names</h1>
      <ul>
        {items.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
export default ArrayComponent;
```

---

## Adding and Removing Items in Array

```jsx
import React, { useState } from 'react';
function MyComponent() {
  const [items, setItems] = useState(['Autumn', 'Spring', 'Winter', 'Summer']);
  const [inputValue, setInputValue] = useState('');
  const addItem = () => {
    setItems([...items, inputValue]);
    setInputValue('');
  };
  const removeItem = (index) => {
    const newItems = [...items];
    newItems.splice(index, 1);
    setItems(newItems);
  };
  return (
    <div>
      <h1>Fruits</h1>
      <ul>
        {items.map((item, index) => (
          <li key={index}>
            {item}
            <button onClick={() => removeItem(index)}>Remove</button>
          </li>
        ))}
      </ul>
      <input
        type="text"
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
      />
      <button onClick={addItem}>Add</button>
    </div>
  );
}
export default MyComponent;
```

---

## Conditional Rendering Using Ternary Operator

```jsx
import React, { useState } from 'react';
function ArrayComponent() {
  const [items, setItems] = useState(['React JS', 'Vue JS', 'Angular JS', 'Vanilla JS']);
  return (
    <div>
      <h1>Front End Languages</h1>
      {items.length > 0 ? (
        <ul>
          {items.map((item, index) => (
            <li key={index}>{item}</li>
          ))}
        </ul>
      ) : (
        <p>No Front End language is available</p>
      )}
    </div>
  );
}
export default ArrayComponent;
```

---

## Inline Style in React

```jsx
import React from 'react';
function MyComponent() {
  return (
    <div style={{ backgroundColor: 'lightblue', padding: '20px', borderRadius: '5px' }}>
      <p style={{ color: 'white', fontSize: '18px' }}>This is a paragraph with inline styles.</p>
    </div>
  );
}
export default MyComponent;
```

---

## Style Using Object

```jsx
import React, { useState } from 'react';
function ToggleMessage() {
  const [isVisible, setIsVisible] = useState(true);
  const toggleVisibility = () => {
    setIsVisible(!isVisible);
  };
  const messageStyle = {
    display: isVisible ? 'block' : 'none',
    color: 'green',
    fontSize: '18px',
    marginTop: '10px'
  };
  return (
    <div>
      <h2>Toggle Message</h2>
      <button onClick={toggleVisibility}>
        {isVisible ? 'Hide Message' : 'Show Message'}
      </button>
      <p style={messageStyle}>This is a hidden message.</p>
    </div>
  );
}
export default ToggleMessage;
```