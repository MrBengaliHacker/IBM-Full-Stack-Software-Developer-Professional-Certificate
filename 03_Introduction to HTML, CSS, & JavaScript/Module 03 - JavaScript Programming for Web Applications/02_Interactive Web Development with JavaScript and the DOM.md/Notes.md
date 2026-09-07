# 1. JavaScript APIs

## Introduction to JavaScript APIs

- The **DOM Level 1 Core** and **Level 1 HTML** specifications contain a large amount of detail.
- This section focuses on commonly used **JavaScript functions and properties** for working with HTML pages.
- These APIs are commonly used when accessing and manipulating **HTML DOM elements** in web pages.

## Common APIs

- The common APIs used in JavaScript applications are:

<p align="left">
  <img src="../../images/common_apis.png" width="550">
</p>

## Retrieving Node References

### `document.getElementById(id)`

- Retrieves a **node reference** for an element using its **`id`**.
- Takes the element's `id` as an argument.
- Returns **one specific element** (HTML or XML) when a matching unique `id` is found.

```javascript
const element = document.getElementById("myElement");
```

### `document.getElementsByTagName(tagName)`

- Retrieves a **NodeList** of elements with a specified **tag name**.
- The NodeList contains an array of all elements in the document matching that tag name.
- For HTML elements, `tagName` is the literal name of the HTML tag.

```javascript
const paragraphs = document.getElementsByTagName("p");
// Returns a NodeList of all <p> elements in the document
```

### Example: Retrieving All Images

```javascript
var imgSet = document.getElementsByTagName("img");

var output = "";

for (var i = 0; i < imgSet.length; i++) {
    output += "<p>Source for image ";
    output += i;
    output += ": ";
    output += imgSet[i].src;
    output += "</p>";
}

document.write(output);
```

- `getElementsByTagName("img")` retrieves all `<img>` elements — the result (a NodeList) is assigned to `imgSet`.
- The code loops through the NodeList and concatenates the results into a **DOM output stream**.
- The **`src`** attribute is a common property for the `img` tag — it indicates the **location of the image source**.
- `document.write()` adds the **script-generated HTML** to the document.


## Adding New Node

### `document.createElement(tagName)`

- Creates a new element with the namespace of the current document.
- After creation, use functions like **`insertBefore`**, **`appendChild`**, or **`replaceChild`** to place the element in the appropriate location.

```javascript
var insertBefore, appendChild, replaceChild; // placement functions
```

### Example: Adding a Node to the Document

```html
<head>
    <script>
        function addPara() {
            var newPara = document.createElement("p");
            var newText = document.createTextNode("Hello World!");

            newPara.appendChild(newText);
            document.body.appendChild(newPara);
        }
    </script>
</head>

<body onload="addPara()">
</body>
```

- A **new paragraph element** is created, including a **text node** with the string `"Hello world!"`.
- The text node is **appended as a child** of the paragraph element.
- The entire paragraph (with text) is then **appended as a child node** at the end of the `<body>` node of the HTML page.


## Modifying An Element's Content

### `element.innerHTML`

- The `innerHTML` property is used to **retrieve or set the contents** of an HTML element.
- It returns all child elements as a **text string**.
- It allows you to change the content of an HTML element.
- Setting `innerHTML` to a string **removes all current child elements**.
- The browser then **parses** the string and sets the new contents.

```javascript
document.getElementById("output").innerHTML = "<strong>Updated content</strong>";
```


## Modifying Inline Styles and Attributes

### `element.style`

- Retrieves or sets the **inline CSS style** for a particular element.
- Using `element.style` to set a style **overrides** any setting from a CSS style sheet for that specific style.
- Format: `element.style.propertyName = value`.

```html
<div id="div1" style="color: blue">
</div>

<script>
    var div1 = document.getElementById("div1");
    div1.style.color = "red";
</script>
```

> **Note:** In contrast, `element.setAttribute('style', ...)` **wipes out all previously set inline CSS styles** — it doesn't merge with existing styles.

### `element.setAttribute(attrName, attrValue)`

- Dynamically **modifies** the attribute of an element.

```javascript
document.getElementById("theImage").setAttribute("src", "another.gif");
```

### `element.removeAttribute(attrName)`

- **Removes** an attribute from an element.

```javascript
document.getElementById("theImage").removeAttribute("src");
```

### `element.getAttribute(attrName)`

- **Retrieves** the value of a specified attribute, if it exists.

```javascript
var src = document.getElementById("theImage").getAttribute("src");
```


## Window Object Methods and Events

### `window.open(url, name, [features, replace])`

- Opens a **new browser window** and returns a **reference** to the new window object.
- Use the returned reference later to **close** the window with `reference_name.close()`.

**Parameters:**

| Parameter | Description |
|---|---|
| **URL** | String indicating the location of the web page to display in the new window. Pass an empty string if writing script-generated content to the new window. |
| **Name** | String specifying the name of the window. |
| **Features** | Optional string specifying window features (placement, dimensions) — a comma-separated list of name-value pairs. |
| **Replace** | Optional boolean. If `true`, the new location **replaces** the current page in browser history. |

```javascript
var newWin = window.open("https://example.com", "exampleWindow", "width=400,height=300");
newWin.close();
```

### `window.onload`

- Starts a function **after the page has loaded**.

```javascript
window.onload = function() {
    addPara();
};
```

- In this example, the `onload` event causes an **anonymous function** to run, which in turn runs the `addPara()` function.

### `window.dump("message")`

- Writes a string into the **console** for the web browser.
- A **less intrusive** way to display diagnostic information than the `alert()` method.

```javascript
window.dump("Debug message");
```

### `window.scrollTo(x-value, y-value)`

- Scrolls the web browser to a particular set of **coordinates** on a page.

```javascript
window.scrollTo(0, 500);
```

### Example: Using `window.onload`

```javascript
window.onload = function() {
    addPara();
};

function addPara() {
    var newPara = document.createElement("p");
    newPara.innerHTML = "Hello world!";
    document.body.appendChild(newPara);
}
```
---

# 2. Client-Side JavaScript: with HTML

## What is a Client-Side Script?

- A **client-side script** is a program that **accompanies** an HTML document, or is **embedded directly** within the HTML document itself.
- The script runs on the **client device** when:
  - The document **loads**, or
  - At another time — e.g., when a **link is activated** or a **button is clicked**.
- Although **JavaScript** is the most widely used scripting language in HTML, **other scripting languages** can also be used.
- Scripts give authors a way to **modify and extend** HTML documents in **highly interactive** ways.


## Scripts in HTML

- Running scripts **after** an HTML document is loaded.
- **Validating forms** or processing input **as it is typed**.
- Responding to **events** on a web page, such as a button click.
- **Dynamically creating** document elements on an HTML page.


## Including Scripts in HTML

There are **two ways** to include scripts in an HTML document:

### Example 1: Inline Script

```html
<script>
    // JavaScript code
</script>
```

- Good for **short scripts**.
- The JavaScript code is written directly inside the HTML document.

### Example 2: External Script File

```html
<script src="/source/script.js"></script>
```

- Preferred when a script is **long**.
- Uses the **`src`** attribute to point to an **external script file**.
- **Use cases**: importing **JavaScript libraries** for complex interactions, or **reusing** the same script across multiple HTML documents.

## When Scripting is Not Available

### The `noscript` Tag

- Some users may **disable JavaScript**, or use a browser that **doesn't support scripting**.
- Place alternative content within the **`noscript`** tag to handle these situations.
- If scripting is **disabled or not supported**, the browser displays the content inside the `noscript` tag.

```html
<script>
    // JavaScript code to retrieve data
</script>

<noscript>
    <p>Access the data from:</p>
    <a href="http://www.someplace.com/data">Access Data</a>
</noscript>
```


## Scripts that are Tied to Intrinsic Events

- Scripts can run when certain **events** occur while a page is running in a browser session.
- Calling a function when an event occurs is called **event binding**.

### Common Events

<p align="left">
  <img src="../../images/common_events.png" width="750">
</p>

| Event | Description |
|---|---|
| `onload` | Runs a script when the browser **finishes loading** a page. |
| `onclick` | Runs a function when the pointing device is **clicked** over an element (e.g., a button) that declares a handler for the event. |
| `onmouseover` | Occurs when the cursor is **moved onto** an element. |

- The **event handler** is a function that declares **what to do** when the event occurs (e.g., what to do when a button is clicked).

### Example: Inline Event Handler

```html
<button type="button" onclick="showAnswers()">Show Solution</button>

<script>
    function showAnswers() {
        alert("A");
    }
</script>
```
- Here, the inline event handler **`onclick="showAnswers()"`** calls the `showAnswers()` function when the button is **clicked**.

---

# 3. Client-Side JavaScript: with DOM

## What is the DOM?

- The **Document Object Model (DOM)** is the **programming interface** between HTML/XHTML and JavaScript.
- The DOM is a **browser-based interface** for applications and scripts to **dynamically access and update** the content, structure, and style of documents.
- **JavaScript** uses the DOM to **access and modify** web page elements in the browser.


## DOM Levels

- The **World Wide Web Consortium (W3C)** released **four levels** of DOM specifications.
- Each successive level provides a **more detailed set of features** for describing structured documents.
- Different browsers have **varying levels of compatibility** with the DOM standard.
- This unit focuses on the **DOM Level 1 Core** and **DOM Level 1 HTML** APIs for accessing HTML elements.
- Most web browsers' JavaScript engines **fully support DOM Level 1**.

<p align="left">
  <img src="../../images/dom_levels.png" width="750">
</p>

## The Basic DOM Hierarchy

| Object | Description |
|---|---|
| **`window`** | At the **top** of the DOM hierarchy — controls the **environment** that contains the document. |
| **`history`** | Keeps internal details about the **recent history** of pages in the browser. Has methods to simulate clicking the **back/forward** buttons. |
| **`location`** | Contains information about the **URL** of a page. |
| **`navigator`** | An object representation of the client's Internet browser (**user agent**). No standard applies to it, so property values are **inconsistent across browsers**. |
| **`screen`** | Derives information about the **user's screen** — e.g., display dimensions. Useful for determining screen size on **mobile devices**. |
| **`document`** | Provides access to **all HTML elements** within a page. Each HTML document loaded into a window becomes a document object. |

<p align="left">
  <img src="../../images/window_object_model.png" width="750">
</p>

## Client-Side Window Object

- The **`window`** object is the **outermost global container** of all objects in the DOM hierarchy.
- When the browser loads a page, a `window` object is **automatically created**.
- You can access `window` properties and functions from your JavaScript code.
- In client-side JavaScript, the **`window` object serves as the global object** — everything in the DOM takes place within a window.


### Predefined Window Methods

- `window.alert`, `window.confirm`, and `window.prompt` dialogs come from the **global window object**.
- The **`window` prefix can be omitted** for methods in the DOM API.

```javascript
window.alert("Hello!");
// is equivalent to:
alert("Hello!");
```
<p align="left">
  <img src="../../images/window_object.png" width="650">
</p>

## Object Model and Tree Structure

- The **object hierarchy** matches the **HTML containment hierarchy** of a document.
- The object diagram can also be represented as a **tree structure**, corresponding to the structure of the HTML document.
- The **branches** of the tree are called **nodes**.

<p align="left">
  <img src="../../images/object_diagram.png" width="650">
</p>

- There are **two types** of nodes in the W3C DOM:

| Node Type | Description |
|---|---|
| **Element nodes** | All HTML tags — e.g., `html`, `head`, `meta`, `title`, `body`. |
| **Text nodes** | Contain the actual **text** that appears between an element's start tag and end tag. |


## DOM Level 2 Tree Example: Form Portion

- The **DOM Level 2 tree** for a form includes **line feeds** between elements, which are treated as **text nodes**.
  - A **line feed text node** appears **before** the `<p>` and `<input>` elements.
  - The `<input>` element is represented as an **element node**.
  - An **additional line feed text node** follows the input element.
- **DOM Level 0** for the same form portion would include only the `form`, `p`, and `input` elements — **without** the line feed nodes.
- **DOM Level 2** adds carriage returns, tabs, and spaces — collectively referred to as **"white space"**.

<p align="left">
  <img src="../../images/dom_level2.png" width="750">
</p>

---

# 4. JavaScript DOM Objects

## DOM Level 2 Node Types

- The **W3C DOM Level 2** defines **12 different types of nodes**, **seven** of which have **direct applicability** in HTML documents.
- Node types not applicable to HTML are **omitted** from the reference table.
- Understanding these numeric node types helps when viewing a **DOM tree**.

### Node Type Constants

Each node type is a **named constant**, also represented by an **integer value**:

| Node Type | Integer Value |
|---|---|
| `ELEMENT_NODE` | `1` |
| `ATTRIBUTE_NODE` | `2` |
| `TEXT_NODE` | `3` |
| `COMMENT_NODE` | `8` |

<p align="left">
  <img src="../../images/dom_level2_nodes.png" width="750">
</p>

## Node Names and Values

```html
<div id="div123">This is DIV example</div>
```
### Element Nodes

- The **node name** for an `ELEMENT_NODE` is the **name of the element/tag**.
  - Example: for a `<div>` element, the node name is `DIV`.

### Attribute Nodes

- If the `<div>` element has an attribute like `id="div123"`:
  - The **attribute name** is `"id"`.
  - The **attribute value** is `"div123"`.
  - Together, this forms a **name-value pair**.

### Text Nodes

```html
<p>This is a paragraph example</p>
```
- Example: if a `<p>` element is followed by some text, the text string has:
  - A **node name** of `#text` (hash-sign-text).
  - A **node value** equal to the **text string itself**.

> These node properties and their corresponding data types can be viewed in a browser's **developer tools** (e.g., Chrome DevTools) when inspecting the DOM tree for an HTML page.

## DOM Level 2 Properties

<p align="left">
  <img src="../../images/dom_level2_properties.png" width="750">
</p>

## Accessing Elements on an HTML Page

- When a document loads, the browser creates **arrays** for: `forms`, `images`, `anchors`, `links`, `applets`, and `embeds`.
- All objects of each type are placed into these arrays, **indexed** in the order they occur in the source document.
- The **first index** of each array starts at **`0`**.
- Each array type (e.g., `forms[]`) contains an array of **elements**, where each `elements[]` index represents the **fields or buttons** in that form.

### Referencing Elements: Positional vs. Named

<p align="left">
  <img src="../../images/reference_element.png" width="750">
</p>

**By relative position:**

```javascript
document.forms[0].elements[0]
```

**By named elements:**

```javascript
document.forms["form1"].elements["field1"]
```

**Shortened form:**

```javascript
document.form1.field1
```

> Since only **one document** can be contained in a window, the **`window` prefix can be omitted**. However, the **`document` prefix cannot be omitted** from the referenced object.


## The `id` Attribute

- The **`id`** attribute identifies an element in a document.
- Scripts use the `id` attribute to refer to an element with a **name matching** the `id` value.

### Conventions for Assigning an `id`

1. The `id` must be a **unique name** within the document.
2. The name must be enclosed in **quotation marks** when assigned to the `id` attribute.
3. The name must **not start with a numeric digit**.

### Retrieving an Element by `id`

```javascript
var aDiv = document.getElementById("elementId");
```

- `document.getElementById()` returns a **node object** matching the specified `id` value, passed as a parameter argument.

> **Recommendation:** when both `id` and `name` attributes are used on the same element, it's suggested to use the **same value** for both.
