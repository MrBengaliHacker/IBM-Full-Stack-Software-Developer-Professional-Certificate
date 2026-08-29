# 1. Introduction to HTML

## What is HTML?

- **HTML** stands for **HyperText Markup Language**.
- HTML can be thought of as **“the language of the Internet.”**

- It is a **markup language** originally designed for **sharing scientific documents**.
- Over time, adaptations to HTML made it suitable for describing many other types of documents that can be displayed as **web pages** on the Internet.

## HTML Elements

- **HTML elements are the building blocks of an HTML page.**
- The pieces of content that form a page are assigned labels such as:
  - `Paragraph`
  - `List`
  - `Table`
- These labels are represented by **tags**.

Browsers **do not display the tags**, but use them to **render** the content on the page.

## Evolution of HTML

HTML has been in **continuous evolution** since it was introduced to the Internet in the **early 1990s**.

HTML is associated with:

- **CERN** — European Organization for Nuclear Research
- **IETF** — Internet Engineering Task Force

The **World Wide Web Consortium (W3C)** made a number of recommendations to the HTML standards over the years.

As HTML evolved:

- New features were continually added.
- Specifications changed over time.
- HTML became suitable for describing different types of documents displayed on the Web.

<p align="left">
  <img src="../images/evolution-of-html.png" width="550">
</p>

## WHATWG and HTML5

- Initially, the **Web Hypertext Application Technology Working Group (WHATWG)** worked independently on recommendations related to HTML.

- In **2007**, the **W3C** formed a working group chartered to work with WHATWG on the development of the **HTML5 specification**.
- The W3C published the specification under the W3C copyright, while a version with a less restrictive license was kept on the WHATWG site.
- Since **2007**, both the **W3C and WHATWG** have worked together on the development of the **HTML5 standard**.

## Objectives of HTML5

1. The HTML5 specification defines a **single language called HTML5** that can be written in either **HTML** or **XML** syntax.

2. It defines a **processing model** that can interoperate with earlier HTML implementations.

3. HTML5 improves the **markup for documents**.

4. It includes **markup and APIs** for modern idioms such as:
   - Web storage
   - Video
   - Audio content

## HTML and HTML5

- When speaking about creating web pages, developers may use the terms **HTML** and **HTML5** interchangeably.

- In general, the term **HTML implies HTML5**.
- Use the full term **HTML5** if you need to differentiate between versions, such as when discussing features new to HTML5.

> **In this course, HTML refers to HTML5 unless specified otherwise.**

---

# 2. HTML Features

## HTML5 Features

- Provides the means to **categorize web pages into different sections**, and includes tools for effective **data management, drawing, video, and audio**.

- Facilitates the development of **cross-browser applications** for the web and portable devices.
- Allows greater **flexibility**, permitting the development of exciting and interactive websites.
- Helps create a **more engaging user experience** — pages designed with HTML5 can provide an experience similar to desktop applications.
- Allows for **enhanced, multiple-platform development** by combining the capability of an **application programming interface (API)**.
- Enables developers to create a **modern application experience** that is uniform across platforms and devices.


## HTML5 Example

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title>Sample Page</title>
    </head>
    <body>
        <p>Example paragraph</p>
        <!-- this is a comment -->
    </body>
</html>
```

- HTML5 documents can use HTML syntax.

- Documents with the `text/html` media type are parsed using **HTML rules**.

- If a document is transmitted with an HTML content type such as `text/html`, it is processed as an **HTML document** by web browsers.

A basic HTML5 document contains elements such as:

| Element | Description |
|---|---|
| `<!DOCTYPE>` | A **declaration tag** representing the document type. It is **not an HTML tag** — it's an instruction to the browser about which HTML version the page is written in. Not required, but should be the **first line** of the code if included. |
| `<html>` | The **root element** of the document tree. Contains all other HTML elements except `<!DOCTYPE>`. |
| `<head>` | Contains the `<title>` tag and other non-visible page setup information. |
| `<body>` | Contains all content that is **displayed on the webpage**. |

### The `<head>` Element Can Contain:

- `title`
- `scripts`
- `style`
- Style sheet links
- Meta information
- Browser support information and other initialization functions

## HTML DOM Tree

- HTML **user agents** (commonly known as **browsers**) parse HTML markup and turn it into a **DOM (Document Object Model) tree**.

- A **DOM tree** is an **in-memory representation** of a document.

- DOM trees contain several kinds of **nodes**, including:
  - `DOCTYPE` node
  - **Elements** (e.g., headers, paragraphs)
  - **Text nodes**
  - **Comment nodes**


## XML Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<html xmlns="https://www.w3.org/1999/xhtml">
    <head>
        <meta http-equiv="Content-Type"
              content="application/xhtml+xml; charset=ISO-8859-1" />
        <title>Example document</title>
    </head>
    <body>
        <p>Example paragraph</p>
    </body>
</html>
```
- **XML** stands for **Extensible Markup Language**.

- **XML (Extensible Markup Language)** documents look similar to HTML documents, except they include an **XML tag** on the first line.
- With XML documents, the **Content-type** must be specified as an XML media type, such as `application/xml`.
- When a document is transmitted with an XML content type, it is treated as an **XML document**, and an **XML processor** parses it.



## Using HTML or XHTML

The choice depends on **how you intend to use the application** — for example, whether you're using **XSLT (Extensible Style Sheet Language Transformations)** to create other documents and resources from your web pages.

| Aspect | HTML | XHTML |
|---|---|---|
| Tag case | Case does **not** matter | Tags **must be lowercase** |
| Well-formedness | Not strictly enforced | **Must be well-formed** |
| End tags | Not always required | **Every element must have an end tag** |
| Attribute values | Quotation marks not strictly required | **All attributes must have a value**, surrounded by double or single quotation marks |
| Error handling | Different case, unmatched quotes, non-terminated/uncontained elements are **allowed and commonplace** | If an **XML parser** encounters malformed syntax, it **stops processing** |

> **Note:** Both HTML and XHTML use the same semantic tags. HTML syntax is generally **less rigorous** than XHTML syntax.

---

# 3. HTML Management and Support

## Key Themes of HTML5

- The syntax HTML5 defines is **compatible with HTML4 and XHTML1** documents.
- HTML5 is defined so that it is **compatible with earlier versions** in the way browsers handle deployed content.
- It **separates conformance requirements** for **user agents** and **authors** — i.e., how browsers treat HTML5 code differs from how page authors treat HTML5 code.

| Audience | Behavior |
|---|---|
| **User agents (browsers)** | HTML5 is defined to **support elements and attributes** of earlier specifications. |
| **Authors** | Several elements and attributes have been **removed** to **simplify the language**. |

- HTML5 includes elements and **application programming interfaces (APIs)** that help create web applications, such as:
  - `<video>` and `<audio>` elements
  - APIs that support the creation of **offline applications**


## Why HTML is Suitable for Web Applications

- **Wide device support** — a broad range of devices have built-in browsers that support HTML5 features.
- **Enhanced APIs** — features like advanced animation, drawings, audio, and video elements improve the user experience.
- **Faster load times** — efficient use of HTML and CSS, while reducing the number of images, leads to faster rendering.
- **Search engine optimization (SEO)** — search engines can use keywords taken from HTML attributes to improve a website's visibility in search results.
  - **Meta tags** are used to provide information to search engines.


## New Elements and Features in HTML5

| Category | Description |
|---|---|
| **New structural elements** | Help logically define and manage the **page structure and content**. |
| **New and refined APIs** | Such as `canvas`, `audio`, and `video` — help with graphics and embedded content, as well as features such as **offline web apps and drag and drop**. |
| **New input attributes** | Added to the `input` element, e.g., `email`, `datetime`, and `number` types. The browser **automatically validates** the input field based on the attribute — no custom validation scripts needed. |
| **Web storage APIs** | Allow data to be stored directly in the browser. |
| **Web workers** | Used for **non-interactive processing** — run processing-intensive tasks without blocking user interaction with the current page. |

---

# 4. HTML Scripting

## What is Scripting?

- **Scripting** within a website is often done through **JavaScript**.
- It can be included:
  - Directly within HTML code, inside the `<script>` tag, **or**
  - Within a **separate file** that is called/linked from the HTML code.
- Scripting provides a **more interactive user experience** when browsing websites.

### Common Uses of Scripting

- **Form validation**
- **Dynamically changing** the content of a website
- **Manipulating images**

> **Recommendation:** Since scripting can be **turned off** by the user, use scripting to enhance a page — but **don't rely on it** for critical functionality.


## When is Scripting Enabled?

Scripting is enabled for a browser context when **both** of these conditions are true:

1. The **browser in use supports scripting**.
2. The **user has scripting enabled**.


## Sandboxed Browsing Contexts

- HTML5 defines a **sandboxed** media type, which specifies an **extra set of content restrictions**.
- Used when **hosting untrusted content**.
- Can be set:
  - At the **page level**, or
  - As an **attribute for embedded objects**.

### Sandboxed iframe Example

```html
<!doctype html>
<div>
    <!-- Embedded object -->
    <iframe src="">
    </iframe>
</div>
```

### Why Sandboxing Matters

- Running a page with an **embedded object** *without* the `sandbox` attribute grants that object the **same permissions** as the rest of your page.

- This **implicitly** gives third-party vendors permission to run scripts with the same permissions as your page — one way **ads can inadvertently be allowed** into your application.
- **To prevent this:** use the `sandbox` attribute on any tag that contains an embedded object.

## The Document Object

- Each **HTML document** loaded into a browser page becomes a **Document object**.

- The **Document object** provides access to all **HTML elements** on a page, and can be accessed from within a script.


## HTML Document API — DOM Tree Accessors

**DOM tree accessors** are HTML document APIs that provide access to all HTML elements on a page. Each is prefixed with the word `document`.

| Property | Description |
|---|---|
| `head` | Returns the `head` element. |
| `title` | Sets or returns the `title` of the document. |
| `images` | Returns an `HTMLCollection` of the `img` elements in the document. |
| `lastModified` | Returns the date of the last modification to the document. |
| `scripts` | Returns an `HTMLCollection` of the `script` elements in the document. |

### `document.head`

`document.head` returns the first `<head>` element that is a child of the `<html>` element, if there is one. Otherwise, it returns `null`.

## DOM Tree Methods

| Method | Description |
|---|---|
| `getElementById('id')` | Accesses the first element with the specific `id`. |
| `getElementsByTagName('tag')` | Returns a nodelist of all elements with the specified HTML tag name. |
| `open()` | Opens an output stream to collect the output from `document.write()`. |
| `write()` | Writes JavaScript code to the document. |
| `close()` | Closes the output stream previously opened with `document.open()`. |


## Example Script with the Document API

```html
<script type="text/javascript">
    function textChecker() {
        var textField1 = document.getElementById('textField1');

        if (textField1.value == "") {
            alert("Please type in the field");
        } else {
            alert("You entered: " + textField1.value);
        }
    }
</script>

<body>
    <input type='text' id='textField1'>
    <input type='button' onClick='textChecker()' value='Submit'>
</body>
```

**How it works:**
1. When **Submit** is clicked, the `textChecker` function runs.
2. `document.getElementById('textField1')` retrieves the contents typed into the input field (id: `textField1`) and stores it in a variable.
3. The value entered in the field is checked.
4. If the field is empty, an alert displays:
   - `Please type in the field`
5. Otherwise, an alert displays the entered value:
   - `You entered: Test`

---

# 5. HTML5 Browser Support

## Browser Support for HTML5

- Not all browsers fully support all the features described in the **HTML5 and CSS3 specifications**.
- **Older browser versions** may not support certain features.
- Browser developers **continually add support** for HTML5 features in newer browser versions.
- For the **most comprehensive support** of HTML5 features, **Google Chrome** can be considered.
- **Support tables** show which features are supported by which browsers and are useful when developing web pages.
- **caniuse.com** provides support tables for HTML5, CSS3, and other web features.

## How different Browsers display HTML5 elements

The `input type="date"` element can behave differently across browsers:

<p align="left">
  <img src="../images/browser_support.png" width="550">
</p>

| Browser | Behavior |
|---|---|
| **Google Chrome** | Displays a calendar for entering the date. |
| **Microsoft Edge** | Displays spinning boxes for entering the date. |
| **Firefox** | Displays the date field as a text field. |

The browsers can also use different date formats, such as:

- `yyyy-mm-dd`
- `mm/dd/yyyy`

These differences can create issues with **input format and validation**.

## HTML5 Browser Support Tables

<p align="left">
  <img src="../images/browser_support_table.png" width="550">
</p>

Support tables show the level of support for a particular HTML5 feature across different browser versions.

- The numbers represent the **browser version**.
- The color indicates the **level of support**:

| Color | Support Level |
|---|---|
| **Green** | Full support |
| **Olive** | Partial support |
| **Red** | No support |

For the `input type="date"` example:

- **Edge, Chrome, and Opera** — Full support.
- **Internet Explorer and Safari** — No support.

> Browser support levels change as developers add new features, so check support tables frequently when the required features are important.

## Verifying HTML5 Browser Support using JavaScript

JavaScript can be used to check whether a particular HTML5 element is supported by a browser.

### Basic Process

1. Create a DOM element using `document.createElement()`, passing the element type as the parameter.
2. As a result, the browser creates the corresponding **DOM object**.
3. If the browser does **not** support that element, the created DOM object still has a set of **common properties**, but **nothing specific** to that element.
4. Test for a **known property or method** on the created DOM object.
5. If that property or method **does not exist**, the browser does **not yet fully support** that DOM element (or HTML5 tag).

Browsers that do not support the element can **fall back** to default behavior — such as displaying the field as a **regular text field**.

### Example: Checking `input type="date"`

```html
<body>
    <form id="thisform">
    </form>

    <script>
        var datepicker = document.createElement("input");
        var formelement = document.getElementById("thisform");
        datepicker.setAttribute("type", "date");
        formelement.appendChild(datepicker);

        if (datepicker.type == "text") {
            alert("Date input not supported");
        }
    </script>
</body>
```
- The browser **dynamically creates** an `input` DOM object and sets its `type` attribute to `"date"`.
- The new element is **appended** to the form (`formelement.appendChild(datepicker)`).
- The browser is then **tested for support** of the `date` input type — if `datepicker.type` reverts to `"text"`, the browser does not support `input type="date"`.
- If unsupported, the browser **falls back** to displaying the field as a **regular text field**.
