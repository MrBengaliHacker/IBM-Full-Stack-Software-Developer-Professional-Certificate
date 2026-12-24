# 1. Introduction to Redux

## Component State vs. Application State

- A **component state** is managed individually by a specific component.
- An **application state** holds information about the entire application.
- You can access the application state from anywhere in your application, not just a specific component.

### Example: E-Commerce Cart

- In an e-commerce application with a cart feature, users should be able to access the cart anywhere in the application to view or edit its contents or check out at any time, regardless of the state of any specific component.

| Aspect | Component State | Application State |
| --- | --- | --- |
| **Scope** | Local to a specific component | Global to the entire application |
| **Access** | Accessed within the component (or passed down via props) | Accessible from anywhere in the application |
| **Management** | Handled individually by each component | Maintained centrally (e.g., via Redux Store) |

## What is Redux?

- **Redux** is a library that helps you handle the application state.
- Instead of individual components handling their own state, Redux maintains the application state and passes information from the application to components whenever called.
- Redux can be used with frameworks other than React, such as **Angular**, **Vue**, and **standard JavaScript**—however, most developers who use React also use Redux.

### The Redux Store

- Redux handles multiple state changes in a place called the **Redux Store**.
- A **store** is a data structure that stores and manages data.
- Developers sometimes refer to the Redux Store as the **single source of truth**.

## When to Use Redux

In general, the larger the application, the more useful Redux potentially becomes. You should consider using Redux when:

- **Your application has a large number of components:** managing all component states individually becomes increasingly difficult as the app grows.
- **You are frequently passing props through the component tree:** instead of passing props repeatedly, Redux provides centralized state access.
- **Components randomly located on the DOM tree share the same data:** passing data from one component to varying locations on the tree becomes cumbersome and hard to track.
- **You need global state updates:** because Redux handles state globally, you can make updates to the state from anywhere in the application, preventing the need to create new objects with each state change.

## Benefits of Using Redux

| Benefit | Description |
| --- | --- |
| **Reduced code complexity & improved readability** | Managing state at the application level reduces complexity; you do not need to reason about a component's particular status to understand the application's behavior at a given point in time. |
| **Predictable application state** | Easier to predict the application state at any particular point in time because you do not need to pass data between components as much. |
| **Easier code maintenance** | Eliminates the need to trace components up and down the tree to determine their state data. |
| **Optimized performance** | Reduces the number of page renders by reloading only the necessary updated parts of the page rather than the entire page. |

---

# 2. Essential Concepts of Redux

## Centralized State Management and Immutability

- Redux offers a **centralized state management system** for your application.
- When you use Redux, you do not need to manage component states—Redux manages states at the **application level**, not individual components.
- Using this approach, you treat component properties as **immutable**: you create **new state objects** rather than changing existing ones.

## Actions, Store, and Reducers Overview

Redux uses **actions**, **stores**, and **reducers** when updating component properties:

| Concept | Role in Redux |
| --- | --- |
| **Store** | Contains all the current states of the application. |
| **Action** | An object called to indicate the need for a state update, but it does **not** specify *how* to change that state. |
| **Reducer** | A function you write to specify *how* to update the state in the store. |

## Example: E-Commerce Application Cart

- From the user's point of view, when they select **Add to Cart**, they expect the total number of items in the cart to increase by the number of items they added.
- Here is what happens behind the scenes with actions, the store, and reducers:

### Action Creators and Dispatching

- When the user selects **Add to Cart**, it starts an **action creator** function (for example, `addItem`).
- The `addItem` function creates and returns an **action object**.
- Your component sends that action object to the store using a **`dispatch`** function.
- This entire process is called **dispatching an action**.

### The Store and State Tree

- The **store** contains all application states, including the state of the cart (such as its current number of items).
- The store uses a data structure called a **state tree** to store and manage the application states.
- The state tree is a JavaScript object with methods for managing its properties.

### The Action Object (`type` and `payload`)

- The **action object** describes the action that needs to be performed.
- It contains properties including:
  - **`type`:** used by the store to determine which reducer should process the action.
  - **`payload`:** stores other data needed to update the state (in the cart example, the cart's increased value).

### Calling the Reducer

- The store calls the **reducer**, which tells it how to change the state.
- When the store receives the action, it calls the appropriate reducer and passes both the **action object** and the **state object** to the reducer function to calculate the new state.
- A reducer is a **pure function**, meaning:
  - It always returns the same output when given the same inputs.
  - It has no side effects or mutating functions.

## Why Use Reducers?

- Using reducers may seem like an extra step in the Redux architecture.
- However, this architecture enables a **predictable state container** by ensuring explicit state changes.
- Separating the action description from the specifics of how the state changes makes reading the code easier when tracking state changes.
- In turn, this makes **debugging easier** and helps **simplify code maintenance**.

---

# 3. Async with Redux

## Synchronous vs. Asynchronous Operations

- **Synchronous (sync) operations:** given two operations, the first must complete execution before the second begins—the first operation **blocks** the second until it finishes.
- **Asynchronous (async) operations:** run in parallel, meaning a second operation can begin execution while the first is still being processed.
- The situation dictates which behavior you need:
  - **When to prefer async:** when you do not want an operation to prevent the user from continuing to use the application. Network requests, memory-intensive calculations, and loading large files should usually be performed asynchronously in the background while the user completes other tasks.
  - **When to prefer sync:** when events must be processed one after another. For example, if a user wants to add two items to a cart, they must first enter the number of items and then click **Add to Cart**. If the click event occurred before updating the item count, an incorrect number could be added.

| Aspect | Synchronous | Asynchronous |
| --- | --- | --- |
| **Execution** | Sequential; one operation finishes before the next begins | Parallel; a second operation can start while the first is processing |
| **Blocking** | Blocks subsequent operations until complete | Non-blocking; runs in the background |
| **Typical Use Case** | Step-dependent actions (e.g., entering cart quantity before clicking Add to Cart) | Network requests, memory-intensive calculations, loading large files |

## Challenges with Asynchronous Operations in Redux

- JavaScript behaves **asynchronously**, but state management in Redux requires **synchronous** behavior.
- **Standard Redux state-change sequence:**
  1. Call an `ActionCreator` function, which returns an `Action` object.
  2. Dispatch the `Action` object to the store.
  3. The store calls the appropriate reducer based on the `Action` object's `type` property.
  4. The reducer updates the state object.
- **Complication example:** if a user needs the application to fetch data from a server and the app behaved synchronously, it would block the user from any other interactions until the server returned the data, causing a frustrating user experience.
- In that case, you want to dispatch operations asynchronously to manage application states and maintain responsiveness—however, actions and reducers alone are not enough to handle asynchronous behavior.

## Role of Middleware

- **Middleware** allows you to interact with asynchronous data in Redux.
- To perform state changes, you use actions provided by the store.
- If necessary, the middleware **intercepts** the actions and delays them to support asynchronous behavior.
- Once the asynchronous process completes, the rest of the Redux flow continues as usual: the reducer receives the action type to compute the new state, and the final action dispatch restores the synchronous data flow.

## Two Popular Redux Middlewares: Thunk and Saga

### Redux Thunk

- Normally, action creators return an action object. With **Thunk**, action creators can also return **functions**.
- These functions allow you to interact with the Redux store and perform both **async operations** (such as API calls) and **synchronous operations** inside them.
- The store then dispatches actions based on the results.
- **Pros:**
  - Suitable for simple applications
  - Relatively easy to learn
- **Cons:**
  - Concurrency issues require careful consideration
  - Does not scale well as the application grows

### Redux Saga

- **Redux Saga** uses special functions introduced in ES6 called **generators**.
- These generator functions, called **Sagas**, allow you to encapsulate logic for handling asynchronous operations.
- Sagas can multitask with the Redux store dispatch process by **pausing and resuming** execution as needed.
- **Pros:**
  - Makes testing and debugging easy
  - Uses pure functions that enable **time travel** and **complex flow logging**
  - Scales well as the application grows
- **Cons:**
  - More complicated to learn due to its robust nature
  - Requires an in-depth understanding of ES6 generators to use effectively

### Thunk vs. Saga Comparison

| Aspect | Redux Thunk | Redux Saga |
| --- | --- | --- |
| **Mechanism** | Action creators return functions | Uses ES6 generator functions (Sagas) |
| **Execution Control** | Performs sync and async calls inside functions, then dispatches actions | Can pause and resume execution to multitask with the dispatch process |
| **Learning Curve** | Relatively easy to learn | More complicated; requires in-depth understanding of generators |
| **Scalability** | Suitable for simple apps; does not scale well | Scales well as the application grows |
| **Testing & Debugging** | Concurrency issues require careful planning | Pure functions; enables time travel and complex flow logging |

---

# 4. Binding Redux and Flow

## Concept of State Change

- In a React application, **state** stores the properties of a component.
- When the state of a component changes, React responds by triggering the re-rendering of the **Document Object Model (DOM)**.
- As an application expands, managing state becomes difficult—state changes may require transferring data between components through a long chain of props, resulting in complicated application code.
- **Redux** solves this problem as an open-source JavaScript library for managing application state. It is commonly used with ReactJS, though not limited to it (it can also be used with other JavaScript libraries such as Angular).
- A conventional React-Redux application comprises a **single store** along with a **single root reducer**. As the application grows more complex, the root reducer splits into smaller reducers that operate on different parts of the state tree.
- While an alternative could be setting a global variable accessible by different components, **React will not react to any changes made in a global variable**.
- Redux provides a central store that reduces code complexity and makes the state-updating process easier.

## Redux Elements Involved in Updating Component Properties

| Element | Description |
| --- | --- |
| **Central Store** | Holds the entire application state in the form of the **state tree**. |
| **Actions** | Information packages sent by the component with a `type` (description) to the reducer. Actions are simple objects conventionally containing two properties: `type` (usually a string identifying the action) and `payload` (an optional property containing data required to perform a task). Their main function is to send data from the application to the Redux store. |
| **Reducer** | A simple function that receives the old state and an action as input and returns an updated state. Since the state is immutable, a reducer always returns a **new state** (an updated copy of the previous state). |
| **Subscription** | Triggered in the components whenever the state is updated in the store. |

## Unidirectional Data Flow in Redux

The data flow in a React-Redux application is **unidirectional** (it only goes in one direction):

1. **User interaction:** begins at the component level when the user interacts with the application UI.
2. **Action dispatch:** this interaction leads action creators to dispatch an action.
3. **Root reducer & filtering:** when dispatched, the action is received by the root reducer and passed on to all reducers. Each smaller reducer uses a `switch` statement to filter out required actions and check if the action's `type` matches.
4. **New state creation:** if the `type` matches, the reducer returns a newly updated state. State never actually mutates in Redux—the reducer always generates a new state that is a copy of the old state with modifications.
5. **Store notification & re-render:** the store informs the component about the new state, and the component retrieves the updated state and re-renders.

## Two-Way Binding vs. One-Way Data Flow

- Earlier, developers used **two-way binding** (used by frameworks like Angular and Ember) to change state data so the UI reflected the change.
- However, as applications expanded, two-way binding negatively affected browser performance and made tracking data flow difficult—even large companies struggled with trivial features like chat.
- In the **one-way data flow** paradigm, building presentational components and wrapping them in containers or a store (as in Redux applications) solves this problem.

## Advantages of One-Way Data Flow in Redux

- **More manageable large applications:** building large, front-end-heavy web applications becomes much more manageable.
- **Easier state management:** separating UI actions from the state changes/updates triggered by those actions makes state easier to manage.
- **Cross-platform reuse with React Native:** you can reuse some of the same containers, actions, and reducers in React Native to quickly create iOS and Android apps (only the presentational components change slightly to use iOS/Android view components instead of HTML).

---

# 5. Introduction to Redux Toolkit

## What is Redux Toolkit (RTK)?

- In the context of React, **Redux Toolkit (RTK)** is an official package provided by the Redux team to simplify Redux development and make it more efficient.
- It includes utilities that streamline common Redux tasks, significantly reduce boilerplate code, and simplify development.
- Reducing boilerplate leads to cleaner, more concise code and faster development time.
- Using RTK makes a Redux codebase cleaner, more organized, and easier to maintain—especially in larger applications where state management can be complex.
- To get started in a React application, install it via `npm` or `yarn`, and ensure `react-redux` is also installed.

## Utilities to Streamline Redux Tasks

| Utility | Description |
| --- | --- |
| **`configureStore`** | Combines several pieces of Redux setup logic into a single function call, including setting up the Redux store with commonly used middleware (such as **Redux Thunk** for async actions) and enabling the **Redux DevTools Extension** for debugging. |
| **`createSlice`** | Allows developers to define **slice reducers** that automatically handle immutable updates to the state, making reducer logic easier to write without worrying about mutating state directly. |

## Redux Toolkit Architecture: Slices and Store

A Redux Toolkit setup contains at least one **slice** file and one **store** file.

### Slice

- A **slice** represents a piece of your application state and the logic to update it.
- Slices are typically defined using the `createSlice` function from Redux Toolkit.
- A slice consists of:
  - **Reducer:** a function that receives the current state and an action and returns a new state based on that action.
  - **Action creators:** functions that create actions to be dispatched to the store.
  - **Initial state:** the initial value of the state slice.

### Store

- The **Redux store** is a single JavaScript object that holds the complete state tree of your application (the source of truth for your data).
- In Redux Toolkit, the store is created using `configureStore`, which takes an object with reducer functions as its argument.
- The store provides:
  - **`getState()`:** accesses the current state.
  - **`dispatch(action)`:** updates the state.
  - **`subscribe(listener)`:** registers listeners for state changes.

### Relationship Between a Slice and the Store

- **Slices** define individual parts of your application state and the logic to update them.
- The **store** combines all slices to form the complete state tree of your application.
- Each slice reducer is added to the Redux store during creation via `configureStore`.
- The store combines all slice reducers into a single reducer using `combineReducers`.
- When actions are dispatched, the store delegates them to the appropriate slice reducers based on their corresponding slice.

## Example: E-Commerce Application

Consider an e-commerce application that tracks the product quantity in a cart, the total bill amount, and super coins earned on a purchase.

### Components of the Application

| File | Role |
| --- | --- |
| `App.jsx` | Parent component |
| `ProductQuantity.jsx` | Displays and increments/decrements the quantity of a product item |
| `CartValue.jsx` | Calculates and displays the total bill amount |
| `CounterSlice.jsx` | Contains the reducer and associated action creators in a single file |
| `Store.jsx` | Stores the Redux state |
| `main.jsx` | Entry point of the application |

### `ProductQuantity.jsx`

```jsx
import React from 'react'
import { useDispatch, useSelector } from 'react-redux'
import { decrement, increment } from '../CounterSlice';

function ProductQuantity() {
  const dispatch = useDispatch();
  const counter = useSelector((state) => state.counter.counter);
  return (
    <>
      <h1>In Cart Product</h1>
      <div className="container">
        <h1> Products Number</h1>
        <div className="quantity">
          <div>Product Quanity</div>
          <a href="#" onClick={() => dispatch(increment())}><span>-</span></a>
          <input type="text" value={counter} />
          <a href="#" onClick={() => dispatch(decrement())}><span>+</span></a>
        </div>
      </div>
    </>
  )
}

export default ProductQuantity
```

- Imports `useDispatch` and `useSelector` hooks from `react-redux` to interact with the Redux store.
- Uses `useSelector` to extract the `counter` state from the Redux store.
- Renders buttons/links to increment or decrement the quantity; clicking them dispatches the `increment` or `decrement` action from `CounterSlice` using `dispatch`.

### `CartValue.jsx`

```jsx
import React from 'react'
import { useSelector } from 'react-redux';

export const CartValue = () => {
  const counter = useSelector((state) => state.counter.counter);

  let totalAmount = counter * 100 + (Math.random() * 15);
  return (
    <>
      <h2>The Total amount is {totalAmount}</h2>
    </>
  )
}
```

- Determines and displays the total bill amount based on the product quantity saved in the Redux store.
- Uses `useSelector` to retrieve the `counter` value from the store and calculates `totalAmount` using the item count and a set price per unit.

### `CounterSlice.jsx`

```jsx
import { createSlice } from "@reduxjs/toolkit";

export const CounterSlice = createSlice({
  name: 'counter',
  initialState: {
    counter: 0
  },
  reducers: {
    increment: (state) => {
      state.counter += 1
    },
    decrement: (state) => {
      state.counter -= 1;
    },
  }
});

export const { increment, decrement } = CounterSlice.actions;
export default CounterSlice.reducer;
```

- Defines a Redux slice named `'counter'`.
- Initializes `counter` state to `0` and defines two reducers: `increment` and `decrement`.
- When `increment` or `decrement` actions are dispatched, they update the counter state accordingly.

### `Store.jsx`

```jsx
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from './CounterSlice'

export default configureStore({
  reducer: {
    counter: counterReducer
  }
})
```

- Configures the Redux store using `configureStore` from `@reduxjs/toolkit`.
- Imports `counterReducer` from `CounterSlice` and sets it as the reducer for the `counter` slice.
- Exports the configured store for use in the application.

### `main.jsx`

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'
import store from './store.js'
import { Provider } from 'react-redux'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <Provider store="{store}">
      <App/>
    </Provider>
  </React.StrictMode>,
)
```

- Serves as the entry point of the application.
- Wraps the `<App />` component with the `<Provider>` component from `react-redux`, passing the Redux `store` as a prop.

