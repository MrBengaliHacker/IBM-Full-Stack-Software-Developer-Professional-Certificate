# CheatSheet: In-depth Understanding of Advanced React Functionality

| Topic | Description |
| --- | --- |
| `useState()` | A React hook used to add and manage state inside functional components by returning the current state value and a function to update it |
| `useEffect()` | A React hook used to perform side effects in functional components, such as fetching data from an API, subscribing to events, or updating the DOM. Passing `[]` runs the effect once when the component mounts |
| Custom hook | A reusable JavaScript function that starts with `use` and abstracts stateful logic so it can be shared across multiple components |
| `fetch` API | A built-in JavaScript method for making asynchronous HTTP requests to retrieve data from external APIs. Requires calling `response.json()` to parse the JSON response |
| Axios | A popular promise-based HTTP client library for browsers and Node.js. It automatically parses JSON responses, making the data available directly via `response.data` |
| Forms (Controlled Component) | In controlled React forms, component state (`useState`) manages the input data using `value` and `onChange`, and `onSubmit` handles form submission |
| React Hook Form | A library that simplifies form state management and validation while reducing unnecessary re-renders |

---

## `useState()`

```jsx
import React, { useState } from 'react';
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
export default Counter;
```

---

## `useEffect()`

```jsx
import React, { useState, useEffect } from 'react';
function SideEffect() {
  const [foods, setFoods] = useState([]);
  useEffect(() => {
    fetch('[https://api.npoint.io/d542b9ad99f501ab3dbf](https://api.npoint.io/d542b9ad99f501ab3dbf)')
      .then((response) => response.json())
      .then((data) => {
        console.log(data);
        setFoods(data);
      })
      .catch((error) => console.error('Error fetching users:', error));
  }, []);
  return (
    <div>
      <h1>Food List</h1>
      <ul>
        {foods.map((food, index) => (
          <li key={index}>
            <h2>{food.name}</h2>
            <p>{food.description}</p>
            <p>{food.price}</p>
            <p>{food.category}</p>
            <p>{food.ingredients}</p>
            <img src={food.image_url} alt={food.name} height="100px" width="100px" />
          </li>
        ))}
      </ul>
    </div>
  );
}
export default SideEffect;
```

---

## Custom Hook

```jsx
// UseToggle.js
import { useState } from 'react';
function UseToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = () => setValue(!value);
  return [value, toggle];
}
export default UseToggle;

// ToggleButton.jsx
import React from 'react';
import UseToggle from './UseToggle';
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

---

## `fetch` API

```js
const apiUrl = '[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)';
fetch(apiUrl)
  .then((response) => response.json())
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.error('There was a problem with the fetch operation:', error);
  });
```

---

## Axios

```js
// Install: npm install axios
import axios from 'axios';
const apiUrl = '[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)';
axios.get(apiUrl)
  .then((response) => {
    console.log(response.data);
  })
  .catch((error) => {
    console.error('There was a problem with the fetch operation:', error);
  });
```

---

## Forms (Controlled Component)

```jsx
import React, { useState } from 'react';
export default function App() {
  const [email, setEmail] = useState('');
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
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </label>
      <button>Submit</button>
    </form>
  );
}
```

---

## React Hook Form

```bash
npm install react-hook-form
```
