# Style in React

Styling in React can be done in various ways, including inline styles, CSS modules, styled components, and more. This reading explores each approach briefly.

---

## Inline Styles

- Inline styles are applied directly to an element using the `style` attribute.
- The styles are specified as a JavaScript object, where the keys are CSS property names and the values are the corresponding CSS property values.

### Example

- The `<div>` element has inline styles applied directly using the `style` attribute.
- The `<p>` element inside the `<div>` also has inline styles applied using the `style` attribute.
- The component renders a `<div>` with a light blue background, padding, and border-radius.
- Inside the `<div>`, the `<p>` element has white text color and a font size of 18 pixels, all styled using inline styles.

---

## CSS Modules

- A CSS module is a file (usually with a `.module.css` extension) that contains a set of CSS rules scoped to a particular component or module in your application.
- These CSS rules are locally scoped to prevent unintended style conflicts between components.

### File: `toggleMessage.module.css`

### Explanation of the Component

| Code | Explanation |
| --- | --- |
| `import styles from './toggleMessage.module.css';` | Imports the CSS module `toggleMessage.module.css` as an object named `styles`. |
| `const [isVisible, setIsVisible] = useState(true);` | Initializes a state variable `isVisible` using the `useState` hook. It represents whether the message paragraph should be visible or not, and it defaults to `true`. |
| `const toggleVisibility = () => {...};` | A function that toggles the visibility of the message paragraph by updating the state variable `isVisible` when the button is clicked. |
| `<p className={isVisible ? styles.message : ''}>This is a hidden message.</p>` | The paragraph element that displays the message. Its class name is set conditionally based on the value of `isVisible`. If `isVisible` is `true`, it applies the `message` class from the CSS module. Otherwise, it applies an empty string, effectively removing any additional styles. |

---

## Styled Components

- CSS can also be applied in React components using JavaScript objects, similar to the `messageStyle` object in the provided React component.
- Example: the `messageStyle` object `{ color: 'green', fontSize: '18px' }` represents CSS properties for color and font size.
- It can also have conditional styling. For example, `{ display: isVisible ? 'block' : 'none' }` dynamically sets the `display` property based on the value of `isVisible`.