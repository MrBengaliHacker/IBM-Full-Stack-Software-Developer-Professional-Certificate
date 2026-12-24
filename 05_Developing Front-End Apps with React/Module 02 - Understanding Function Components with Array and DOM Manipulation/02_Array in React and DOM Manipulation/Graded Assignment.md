# 📝 Module 2 Graded Quiz: Understanding Function Components with Array and DOM Manipulation

### 1. Which of the following function component principles helps you identify errors well?

- **A.** Composition
- **B.** Reusability
- **C.** Customization
- **D.** Unidirectional data flow

✅ **Correct Answer:** **D. Unidirectional data flow**

---

### 2. What purpose does higher-order function component composition serve?

- **A.** Arranging components in a hierarchy
- **B.** Passing data from a parent component to its child
- **C.** Transferring data between components
- **D.** Adding features without rewriting code

✅ **Correct Answer:** **D. Adding features without rewriting code**

---

### 3. How does the hierarchy principle benefit component organization in React?

- **A.** It enables component manipulation by the virtual DOM.
- **B.** It enables efficient data passing.
- **C.** It allows easy manipulation of component states.
- **D.** It provides modular design using parent-child components.

✅ **Correct Answer:** **D. It provides modular design using parent-child components.**

---

### 4. Which hook function should you use to update the user's name from "Marie" to "Marie Torres" in React?

- **A.** setButtonClicked("Marie Torres")
- **B.** setName("Marie Torres")
- **C.** updateName("Marie Torres")
- **D.** useState("Marie Torres")

✅ **Correct Answer:** **B. setName("Marie Torres")**

---

### 5. If you allow users to collapse or expand a section for better readability, which approach would provide the best user experience to control screen clutter?

- **A.** Use setName to update the information.
- **B.** Display the information alongside the other content.
- **C.** Use useState for rendering the conditional information.
- **D.** Create a separate component with a toggle button.

✅ **Correct Answer:** **D. Create a separate component with a toggle button.**

---

### 6. Which phase of a functional component's lifecycle does React use to initialize a component and prepare it for rendering on the DOM?

- **A.** Updating phase
- **B.** Error-handling phase
- **C.** Mounting phase
- **D.** Unmounting phase

✅ **Correct Answer:** **C. Mounting phase**

---

### 7. Examine the following code:

```jsx
useEffect(() => {
  fetch('https://api.example.com/products')
    .then(response => response.json())
    .then(data => setProducts(data))
    .catch(error => console.error('Error fetching products:', error));
}, []);
```

What purpose does the empty dependency array, [], serve?

- **A.** It triggers a re-render of the component whenever the data changes.
- **B.** It fetches the product data only once when the component mounts.
- **C.** It responds to user actions and state modifications.
- **D.** It declares and initializes state variables within the component.

✅ **Correct Answer:** **B. It fetches the product data only once when the component mounts.**

---

### 8. Which of the following methods directly removes elements from an array by modifying the original array?

- **A.** slice
- **B.** filter
- **C.** splice
- **D.** map

✅ **Correct Answer:** **C. splice**

---

### 9. Which of the following can you use to provide additional data about an HTML element?

- **A.** Nodes
- **B.** Events
- **C.** Props
- **D.** Attributes

✅ **Correct Answer:** **D. Attributes**

---

### 10. Which key benefit of React's virtual DOM enables efficient updates?

- **A.** Cross-platform compatibility
- **B.** Debugging and testing
- **C.** Simple development
- **D.** Re-rendering only the updated component

✅ **Correct Answer:** **D. Re-rendering only the updated component**