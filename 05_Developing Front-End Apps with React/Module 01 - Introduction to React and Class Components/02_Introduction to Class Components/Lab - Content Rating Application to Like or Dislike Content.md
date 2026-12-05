# Lab: Content Rating Application to Like or Dislike Content

## What You Will Learn

- Create a React component called `ContentRating` that lets users rate material by clicking **like** or **dislike** buttons.
- When the component is rendered for the first time, both the like and dislike counts are set to zero.
- A method changes the state to add one to the number of likes when the user selects the like button.
- In the same way, clicking the dislike button adds one to the number of dislikes.
- This lets users rate content interactively and gives feedback to content creators.

## Learning Objectives

After completing this lab, you will be able to:

- Handle the component state in React using state variables to keep track of the number of likes and dislikes
- Execute event handling when a user selects a button to like or dislike content
- Create components and reuse them by building a Toggle component that includes both the content and rating features
- Create an interactive user interface with React that can handle state and user events and render complex UI elements

## Prerequisites

- Basic knowledge of HTML
- Intermediate knowledge of JavaScript
- Basic knowledge of React class components and state management

---

## Step 1: Setting Up the Environment

1. From the menu at the top of the lab, click the **Terminal** tab at the top-right of the window, then click **New Terminal**.
2. Clone the boilerplate template for this React application:

   ```bash
   git clone https://github.com/ibm-developer-skills-network/content_rating.git
   ```

3. The command creates a `content_rating` folder under the `Project` folder. It includes the class component `ContentRating.jsx` and a CSS file `ContentRating.css`.

   ```text
   content_rating
   ├── public
   ├── src
   │   ├── assets
   │   ├── Components
   │   │   ├── ContentRating.css
   │   │   └── ContentRating.jsx
   │   ├── App.css
   │   ├── App.jsx
   │   ├── index.css
   │   └── main.jsx
   ├── .eslintrc.cjs
   ├── .gitignore
   ├── index.html
   ├── package-lock.json
   ├── package.json
   ├── README.md
   └── vite.config.js
   ```

4. Go inside the `content_rating` folder in the terminal:

   ```bash
   cd content_rating
   ```

5. Check that the cloned code works:

   ```bash
   npm install
   ```

   - Installs all the necessary packages to execute the application.

   ```bash
   npm run preview
   ```

   - Runs the application on port **4173**.

6. To view the application:
   - Click the **Skills Network** icon on the left.
   - In the **Skills Network Toolbox**, click **Launch Application**.
   - Enter port number **4173** in **Application Port** and click the launch icon.
7. The output displays the heading **Text Content Rating**.
8. *(Optional)* Preserve your latest work by adding, committing, and pushing it to your GitHub repository, so you can resume where you left off.

---

## Step 2: Setting the Initial State

1. Open `ContentRating.jsx` in the `Components` folder of the `src` directory in your cloned `content_rating` folder.
2. The basic structure of the component:

   ```jsx
   import React, { Component } from 'react';
   import './ContentRating.css';

   class ContentRating extends Component {
     constructor() {
       super();
     }
     render() {
       return (
         <>
         <h1>Text Content Rating</h1>
         </>
       );
     }
   }

   export default ContentRating;
   ```

3. Initialize the states for the likes and dislikes count inside the constructor, after the `super()` method. Create a `this.state` object and set `likes` and `dislikes` to `0`:

   ```javascript
   this.state = {
     likes: 0,
     dislikes: 0
   };
   ```

4. Remove the `<h1>Text Content Rating</h1>` element. Under `return`, inside the fragment `<>...</>`, create a `div` with the class name `content-rating`:

   ```jsx
   <div className='content-rating'></div>
   ```

   - This `div` acts as the parent `div` for the other tags.
5. Create a `<p>` tag inside the `div` with some content related to any topic that users can like or dislike:

   ```jsx
   <div className='content-rating'>
       <p>
       //Add text here
       </p>
   </div>
   ```

6. Create one more `div` with the class name `rating-buttons` after the paragraph tag, inside the parent `div`:

   ```jsx
   <div className='content-rating'>
       <p>
       //Add text here
       </p>
       <div className='rating-buttons'></div>
   </div>
   ```

7. Create two buttons inside the `rating-buttons` `div`, one for like and one for dislike. Display the values of the variables initialized under `this.state` as text within the buttons:

   ```jsx
   <div className='content-rating'>
       <p>
       ---Add text here---
       </p>
       <div className='rating-buttons'>
       <button className="like-button">
           Like ({this.state.likes})
         </button>
         <button className="dislike-button">
           Dislike ({this.state.dislikes})
         </button>
       </div>
   </div>
   ```

---

## Step 3: Create Event Handling

1. In this step, you create events that handle the clicks on the like and dislike buttons.
2. Create two event handlers under the `this.state` object: `handleLike` for the like button and `handleDislike` for the dislike button:

   ```javascript
   constructor() {
     super();
     this.state = {
       likes: 0,
       dislikes: 0,
       handleLike:() => {

       },

       handleDislike:() => {

       }
     }
   }
   ```

3. Write the logic in these two handlers to increase the likes and dislikes values:

   ```javascript
   constructor() {
     super();
     this.state = {
       likes: 0,
       dislikes: 0,
       handleLike:() => {
         this.setState((prevState) => ({
           likes: prevState.likes + 1
         }));
       },

       handleDislike:() => {
         this.setState((prevState) => ({
           dislikes: prevState.dislikes + 1
         }));
       }
     }
   }
   ```

### Explanation

- The arrow functions `handleLike` and `handleDislike` are called when the user clicks the "like" or "dislike" button, respectively.
- The functions use the `setState` method to update the component's state.
- Inside `setState`, the previous state (`prevState`) is accessed, which holds the state of the component before the update.
- The likes or dislikes count is incremented by one and set as the new state value.
- This ensures that each button click accurately updates the corresponding count in the component's state.

---

## Step 4: Call Event Handlers

1. Call the event handlers on the click of the like and dislike buttons.
2. Use the `onClick` event on the buttons and call `handleLike` and `handleDislike` on the **Like** and **Dislike** buttons, respectively:

   ```jsx
   <button className="like-button" onClick={this.state.handleLike}>
       Like ({this.state.likes})
   </button>
   <button className="dislike-button" onClick={this.state.handleDislike}>
       Dislike ({this.state.dislikes})
   </button>
   ```

---

## Final Code: `ContentRating.jsx`

```jsx
import React, { Component } from 'react';
import './ContentRating.css';

class ContentRating extends Component {
  constructor() {
    super();
    this.state = {
      likes: 0,
      dislikes: 0,
      handleLike: () => {
        this.setState((prevState) => ({
          likes: prevState.likes + 1
        }));
      },

      handleDislike: () => {
        this.setState((prevState) => ({
          dislikes: prevState.dislikes + 1
        }));
      }
    };
  }

  render() {
    return (
      <>
        <div className='content-rating'>
          <p>
            sss React, a JavaScript library developed by Facebook, has revolutionized the landscape of front-end web development with its component-based architecture. At its core, React enables developers to break down complex user interfaces into reusable, encapsulated components, each managing its own state and behavior. By utilizing a virtual DOM, React efficiently updates the UI in response to changes in data, resulting in faster and smoother user experiences. Widely adopted for building single-page applications (SPAs), web applications, and even mobile apps through frameworks like React Native, React offers a declarative approach to UI development, where developers describe how the UI should look based on the application state. Its ecosystem is rich with tools and libraries, such as React Router for navigation and Redux for state management, facilitating the creation of robust and scalable applications. With its emphasis on component reusability, performance optimizations, and developer-friendly features, React has become a cornerstone of modern web development, empowering developers to create dynamic and interactive user interfaces with ease.
          </p>
          <div className='rating-buttons'>
            <button className="like-button" onClick={this.state.handleLike}>
              Like ({this.state.likes})
            </button>
            <button className="dislike-button" onClick={this.state.handleDislike}>
              Dislike ({this.state.dislikes})
            </button>
          </div>
        </div>
      </>
    );
  }
}

export default ContentRating;
```

---

## Summary

- Initial state: `likes` and `dislikes` start at `0` in the constructor.
- Event handlers `handleLike` and `handleDislike` use `setState` with `prevState` to add one to the matching count.
- The `onClick` event on each button calls its handler.
- The buttons display the current counts from `this.state`.