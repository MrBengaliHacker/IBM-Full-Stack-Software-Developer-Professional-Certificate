# 1. HTML5 Tags and Structural Elements

## HTML5-Specific Elements

<p align="left">
  <img src="../images/tags1.png" width="550">
</p>

<p align="left">
  <img src="../images/tags2.png" width="550">
</p>

- HTML5 introduced many **specific elements** with intuitive names.
- Examples:
  - `<audio>` — used to embed **sound content**.
  - `<canvas>` — used for **graphical content**.
- Not all HTML5 elements are covered here.

### HTML Comments

- Comments can help developers **explain what the code does**.
- Browsers **do not display comments**, unless the user views the source code.

```html
<!-- This is a comment -->
```

## Division-Based Layout

<p align="left">
  <img src="../images/webpage_layout.png" width="650">
</p>

- In a division-based layout, each part of a page that needs different formatting can be separated into its own **division**.
- Natural divisions may include:
  - The **page title**
  - A **banner** with selectable tabs
  - An **area for the image**
  - **Blocks** for text and thumbnail images
- The `<div>` tag was **not introduced in HTML5**, but it is a good starting point for laying out a page or document.
- Other HTML5-specific structural elements can be used inside `<div>`.


## Semantic Meaning of Elements

- Most HTML elements have **semantic meaning** — the element describes either the **function** or the **type of data** it contains.
  - Example: a `<p>` element is a **paragraph** that usually contains text.
- In contrast, `<div>` has **no innate semantic meaning** — it only provides **logical grouping** of content.
- **Recommendation:** use dedicated semantic elements to mark up your website, rather than relying only on generic `<div>` or `<span>` elements.

## HTML5 Structural Elements

| Element | Description |
|---|---|
| `<article>` | Defines a block of content that can be distinguished from the rest of the page. |
| `<section>` | Defines a **logical separation** in a document, such as numbered chapters of an online manual. |
| `<header>` | Groups the **headers** for a page. |
| `<footer>` | Defines the area at the **bottom of the page**. |
| `<aside>` | Provides **additional information** related to the main discussion. |
| `<figure>` | Defines a **self-contained element** referred to from the main content. Can contain graphics, images, or code sections. |
| `<figcaption>` | Defines the **caption** for the contents of a `<figure>` element. |

## Example of Structural Elements

```html
<body>
    <article>
        <header>
            <h1>G8 summit protests</h1>
        </header>

        <div>
            <section id="public">
                <h1>Public demonstrations</h1>
                <p>...more...</p>
            </section>

            <section id="control">
                <h1>Crowd control</h1>
                <p>...more...</p>
            </section>
        </div>

        <footer>
            <p>Published <time datetime="2018-12-20">Dec 20, 2018</time></p>
        </footer>
    </article>
</body>
```

- An `<article>` can be used to create an **online news report**.
- The article can include a `<header>`.
- Content within the article can be divided into `<section>` elements, each with its own header.
- A `<footer>` can be included at the bottom of the page.
- An `<aside>` can provide additional related information or resources without detracting from the main discussion.

## Navigational Elements

```html
<body>
    <nav>
        <div class="menu">
            <a href="#">Home</a> |
            <a href="about.html">About</a> |
            <a href="register.html">Register</a> |
            <a href="#">Sign in</a>
        </div>
    </nav>

    <h1>Pages for you</h1>
</body>
```
- Websites typically have sections dedicated to **navigational links** — either to other sites, or for moving between pages of a single application.
- In HTML5 syntax, these navigational links are placed inside a **`<nav>`** tag.
- The `<nav>` tag is a **convenience tag** for grouping navigational links on a web page.

---

# 2. HTML5 Input Element — Attributes for the Input Tag

## Input Type Attributes

### `input type="color"`

- Allows the user to **select a color**.
- The dialog varies depending on the **browser**.
- **Not all browsers support this input type** — in non-supporting browsers, it's displayed as a **regular text input field**, into which the user might type a valid color name or color code.

```html
<input type="color">
```

### `input type="date"`

- A **date control** (year, month, day) with **no time zone**.
- The input dialog **varies from browser to browser**.

```html
<input type="date">
```

### `input type="datetime-local"`

- Provides input for a **date and time** (year, month, day, hour, minute, AM/PM) with **no time zone**.
- Displayed as a **drop-down calendar** in Google Chrome.
- Time can be **typed** or entered using the **spinner control**.

```html
<input type="datetime-local">
```

### `input type="email"`

- Displayed as a **regular text input field**.
- Provides **feedback** when the input does not follow the **email format**.

```html
<input type="email">
```

### `input type="number"`

- Takes a **numeric value** as input.
- You can optionally specify:
  - **Minimum** value
  - **Maximum** value
  - **Step size**
- Example: if min/max are set to `5` and `10`, only numbers in that range are available for selection.

```html
<input type="number" min="5" max="10">
```

### `input type="range"`

- Takes a **numeric range** as input.
- Only numbers within the specified **minimum and maximum** are available for selection.
- Displays a **slider** with a range of values between minimum and maximum.
- Only the **slider itself** is shown — **additional JavaScript** is needed to display the current value of the slider.

```html
<input type="range" min="5" max="10">
```

### `input type="search"` vs. `input type="text"`

- Differences between the two are **mostly stylistic**.
- **WebKit-based browsers** return a **history of recently searched text strings**.
- On **Safari**, the search input field has **rounded corners**.

```html
<input type="search">
```

### `input type="tel"`

- Expects a **telephone number** as input.
- On its own, `input type="tel"` provides **nothing more than a text entry field**.
- Does **not enforce numeric-only input**, since many telephone numbers include other characters (e.g., `+`, `-`).
- You must supply your **own pattern matcher** (via the `pattern` attribute) if you want the browser to validate the telephone number.

```html
<input type="tel" pattern="[parameters]">
```

### `input type="url"`

- Used to validate that the user typed in a **properly formatted URL** or web address.

```html
<input type="url">
```


## The `datalist` Feature

- `input list="some_list"` uses the **datalist** feature.
- **Not to be confused** with the `<select>` element — `datalist` options are only **suggestions**.
- Useful for **auto-complete functionality**.
- Fill the list by nesting `<option>` elements inside the `<datalist>` tag.

```html
<input type="text" list="fruits">

<datalist id="fruits">
    <option value="apples"></option>
    <option value="bananas"></option>
    <option value="oranges"></option>
</datalist>
```


## Placeholder Text

- **Placeholder text** provides hints about what the input text format should look like.
- Fills the input field with example values in a **lighter shade of text**.
- The form does **not submit** the placeholder text value if the input is not overwritten.

```html
<input type="email" placeholder="example@email.com">
```


## The `required` Attribute

- Implies that **some text must be typed**.
- The requirement to type input applies **even if the field contains placeholder text**.

```html
<input type="email" required>
```


## Validation Fallback

What happens if **browser-based validation** is not supported for these input attributes? Several options exist:

1. **Use JavaScript and jQuery libraries** to perform validation.
2. **Assume broader future support** — more browsers will support these features over time, and leave **final validation to server-side processing**.
3. **Code client-side validation** attached to the **form submit event handler**, to validate all fields on the form when it is submitted.

---

# 3. CSS - Styling HTML

## HTML5, JavaScript, and CSS Together

- By combining **HTML5, JavaScript, and CSS**, developers can create web pages that display on **desktop computers and mobile devices**.
- These technologies enable **rich, interactive applications** without requiring plug-in technologies like the **Flash media player**.
- HTML documents can be rendered:
  - In a **browser window**, or
  - Through a **speech synthesizer**, providing **assistive technology** for vision-impaired users.
- **Meeting accessibility requirements** is one advantage of using HTML markup over browser plug-ins for delivering interactive content.


## What is CSS?

- **CSS** is the **design** layered over the top of an HTML web page.
- CSS is a **style sheet language** that describes how HTML elements are displayed.
- What makes it "**cascading**" is that developers can apply CSS to create a **uniform look** throughout each element of each page of a website.
- **Child and descendant elements** often **inherit** styles defined for parent elements — though exceptions to this rule exist.


## Separating Data from Design

- For websites, it's important to **separate the data from the design**:
  - **Data** is sent to the browser via **HTML**.
  - **Design** is applied to that data via **CSS**.
- This separation:
  - Allows people to render a web page **without the design**, if they have special accessibility needs.
  - Allows machines (such as **search engines**) to **index** a website without the design interfering.


## Where CSS Can Be Coded

CSS can be coded in one of three places:

1. As a **style attribute** in an HTML tag.
2. In the **head section** of a document.
3. In an **external document**.

> **Preference:** code CSS in **external documents** (referred to as **style sheets**).

## What Elements Can CSS Control
CSS can control a document's appearance and specify style rules for:

- Fonts
- Text
- Colors
- Backgrounds
- Sizes
- Borders
- Spacing
- Positioning
- Visual effects
- Tables
- Lists


## CSS Selector Syntax

CSS style rules are structured like this:

```css
selector {
    property: value;
}
```

The `selector` can be one of the following:

| Selector Type | Syntax | Example |
|---|---|---|
| **HTML tag** | Tag name directly | `a`, `div`, `li`, `label` |
| **ID reference** | Preceded by `#` | `#header` |
| **Class reference** | Preceded by `.` | `.button` |


## Base Style

- When designing a site, **begin by establishing the base style** — typically by styling the `<body>` tag.

```css
body {
    background-color: #f5f5f5;
    color: #000000;
    margin: 0;
    padding: 0;
    text-align: left;
    font-size: 100%;
    font-family: sans-serif;
}
```

This example:
- Sets the **background color** to off-white (`background-color`).
- Ensures the **font color** is black (`color`).
- Ensures all content edges match the **edge of the browser window frame** (`margin` and `padding`).
- **Horizontally aligns** textual content to the left (`text-align`).
- Sets the **font size** to the browser's default and uses a **sans-serif** font family (`font-size`, `font-family`).


## Guidelines For Base Style

| Property Type | Guideline |
|---|---|
| **Color** | Use **Red-Green-Blue (RGB) hexadecimal** light values. |
| **Size** | Use **pixels** (`px`), **em** (font size × specified number), or **percentage** (`%`). |
| **Text alignment** | `left`, `right`, or `center`. |
| **Floats** | `left` or `right`. |
| **Vertical alignment** | `top`, `middle`, or `bottom`. |
| **Fonts** | Specific font, font family (`serif`, `sans-serif`, `monospace`), or a downloadable font. |

## Website Layout Types

One important design decision is whether to use a **fluid** or **fixed** layout.

### Fluid Layout

- The height and width of elements are **flexible**.
- Elements can expand or contract based on the browser window, operating system, and other user preferences.
- Usually specified using **percentages and `em`**.

### Fixed Layout

- The height and width of elements are **fixed**.
- Values remain the same regardless of the operating system or browser.
- Usually specified using **pixels (`px`)**.

> The choice between fluid and fixed layouts depends on the **type and amount of content** and the **target audience** of the website.

## Referencing CSS from HTML

To apply CSS, the browser must be told **where to look for it** — this is the **only true point** where HTML references CSS. There are **three ways** to make this reference:

### 1. Inline CSS

- Used for a **single HTML element**.
- The HTML document can get **messy quickly** as more styles are added.
- Implemented using the `style` attribute inside an HTML element.

```html
<p style="color: red;">A red paragraph.</p>
```

### 2. Internal CSS

- Used for a **single page**.
- "Dirties" the page with non-HTML code.
- If copied and pasted across multiple pages, it **increases page load time**, causing users to wait longer.
- Implemented using the `<style>` tag, with CSS code inside.

```html
<style>
    body {background-color: yellow;}
</style>
```

### 3. External CSS

- Used to style an **entire website**.
- Can be **linked** from multiple pages — ensures **clean HTML** and a **smaller page size**.
- Implemented using the `<link>` tag, added to the `<head>` section of the HTML.

```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

## CSS Precedence

- A combination of Inline, Internal, and External CSS can be used, although this is **not recommended**.
- If multiple CSS methods apply to the same element, the method with the **higher priority** overrides the others.

**Order of precedence (highest to lowest):**

1. **Inline CSS**
2. **Internal CSS**
3. **External CSS**

---

# 4. CSS Frameworks

## What is a CSS Framework?

- A **framework** provides a **foundation** on which you can build your code.
- **CSS frameworks** provide the tools needed to spin up a **basic user interface (UI)**.
- Benefits include making it easier to:
  - Implement various **visual elements** on a page — navigation bars, forms, grids.
  - Create **dynamic and responsive** websites suitable for any screen size.
- Since a framework must be chosen from the **start of a project**, it's important to know the different types available.
- Different frameworks focus on different features — identify which matter most to your project before choosing one.


## Types of CSS Frameworks

There are **two types** of CSS frameworks: 

1. **Utility frameworks**
2. **Component frameworks**

### Plain/Vanilla CSS

- **Vanilla CSS** means using plain CSS without a framework.
- It gives complete freedom to style everything exactly as desired.
- However, you must style every component yourself, which requires more **time and effort**.

## Utility-First Frameworks

- Utility-first frameworks provide **utility classes** that generally apply to a single CSS property or purpose.
- These classes can be applied directly in the HTML `class` attribute.
- They allow developers to build their own styles while saving time.

### Example

Instead of writing:

```css
text-align: center;
```

A utility framework might provide:

```html
class="text-center"
```

### Advantages

- Saves development time.
- Provides flexibility to create custom designs.
- Helps maintain consistency in:
  - Colors
  - Spacing
  - Typography
  - Shadows
  - Other design-system elements
- Useful for creating **responsive websites**.

### Disadvantages

- Styles are mixed directly into HTML classes, reducing **separation of concerns**.
- HTML markup can become more **verbose**.
- Using many utility classes can increase the download size of markup and potentially slow down web pages.

### Tailwind CSS

- **Tailwind CSS** is a popular utility-first CSS framework.
- It provides classes that can be **composed to build designs directly in the markup**.
- The `hover:` modifier applies a class only when the user hovers over an element.
- Responsive modifiers such as `md:` can apply styles at specific screen sizes.
- In Tailwind, `md:` applies when the screen size is **greater than 768 pixels wide**.
- Modifiers make it easier to create **responsive websites**.

### Responsive Example

```html
<img class="w-16 md:w-32 lg:w-48" src="...">
```

- `w-16` (64px) applies by default.
- `md:w-32` (128px) applies on medium screens.
- `lg:w-48` (192px) applies on large screens.
- This saves time when styling several different elements.

## Component Frameworks

- Component frameworks provide **pre-styled components and templates** that can be easily added to a website.
- They require less CSS knowledge and make it easier to maintain **consistent styles**.

### Advantages

- Allows websites to be developed **rapidly**.
- Requires less time to style individual elements.
- Makes it easier to maintain **uniform styles**.
- Requires only limited CSS knowledge for basic features.

### Disadvantages

- Limits customization to the components provided by the framework.
- The framework may not provide the exact component needed.
- Can include **overhead code** for components that are not used.

## Bootstrap

- **Bootstrap** is a popular component-based CSS framework.
- It provides a **feature-packed frontend toolkit** for building fast and responsive websites.
- It provides pre-styled components such as:
  - Buttons
  - Links
- It also provides complete templates, ranging from:
  - Entire websites
  - Simple sign-in pages
- Bootstrap saves time when designing webpages and helps maintain **style consistency**.
- Only **limited CSS knowledge** is needed to use its basic features.
- Bootstrap has a **limited amount of component styles** available.

## CSS Framework Example: Vanilla CSS vs Tailwind CSS vs Bootstrap

### Vanilla CSS

```css
a {
    color: red;
    text-decoration: underline;
}

a:hover {
    color: rgb(185, 28, 28);
}
```

### Tailwind CSS

```html
<a href="..." class="underline text-red-500 hover:text-red-700">
    Dangerous Link
</a>
```

- `hover:` is a **modifier** that applies the class when the user hovers over the element.

### Bootstrap

```html
<a href="..." class="link-danger">
    Dangerous Link
</a>
```

- Bootstrap provides the **danger link styling as a ready-made component/class**.

## Tailwind CSS vs Bootstrap

| Feature | Tailwind CSS | Bootstrap |
|---|---|---|
| Framework type | Utility-first | Component |
| Main approach | Utility classes | Pre-styled components |
| Customization | More flexible | More limited to provided components |
| Development | Build designs from utility classes | Use ready-made components |
| Example | `text-center` | `link-danger` |
