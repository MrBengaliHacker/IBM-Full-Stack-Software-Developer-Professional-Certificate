# 7. Cheatsheet: JavaScript Programming for Web Applications

<table>
<tr>
<th>Class or Method</th>
<th>Description</th>
<th>Example</th>
</tr>

<tr>
<td><code>appendChild()</code></td>
<td>An HTML DOM method that, after creating an element, you can use this function to place the element in the appropriate location within the document. The element to append is the only parameter.</td>
<td>

```html
// Creates the element <p> and text "Hello World".
// Appends Hello World <p> to the HTML document.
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

</td>
</tr>

<tr>
<td><strong>Arrays</strong></td>
<td>Created by declaring the array elements in <code>[ ]</code>. An array can be assigned to a variable, usually using the keyword <code>const</code> or <code>var</code>. Arrays use zero-based indexing to access their elements.</td>
<td>

```javascript
const Beatles = ["Ringo", "Paul", "George", "John"];
// Here Beatles[0] is "Ringo".
```

</td>
</tr>

<tr>
<td><code>Date()</code></td>
<td>Constructor is <code>new Date([optional parameters])</code>. If declared with no parameters, returns the current local date and time. New dates can be created by passing parameters to the <code>new Date</code> function.</td>
<td>

```javascript
// Create a new date from a string
var newDate = new Date("2021-1-17 13:15:30");

// Create a new date instance representing Jan 17, 2021 00:00:00
// Note: the month number is zero-based
var newDate = new Date(2021, 0, 17);
```

</td>
</tr>

<tr>
<td><code>document.createElement()</code></td>
<td>Takes one tag name parameter and creates an element with that name. Can place the element elsewhere on the page using functions like <code>insertBefore()</code>, <code>appendChild()</code>, <code>replaceChild()</code>.</td>
<td>

```html
// Creates the element <p> and text "Hello World".
// Appends Hello World <p> to the HTML document.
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

</td>
</tr>

<tr>
<td><code>document.createTextNode()</code></td>
<td>Takes a string as input text and returns a text node with the input text.</td>
<td>

```html
// Creates the element <p> and text "Hello World".
// Appends Hello World <p> to the HTML document.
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

</td>
</tr>

<tr>
<td><code>document.getElementById()</code></td>
<td>A method of the DOM that takes an ID value parameter and returns an element that matches the id.</td>
<td>

```html
// Changes the content of the div to "Hello World!"
<div id="div1">
  <p>Hello</p>
  <p>Hello</p>
</div>

<script>
  document.getElementById("div1").innerHTML = "<p>Hello World!</p>";
</script>
```

</td>
</tr>

<tr>
<td><code>document.getElementsByTagName()</code></td>
<td>A method of the DOM that takes a tag name parameter and returns an array called "NodeList" that contains elements with the specified tag name.</td>
<td>

```javascript
// Gets an array of all elements in a document with the <p> tag.
var tagNameArray = document.getElementsByTagName("p");
```

</td>
</tr>

<tr>
<td><code>document.write()</code></td>
<td>Writes HTML or JavaScript to a document. Note that it overwrites any other text in the document, so it is mostly used for testing purposes only.</td>
<td>

```javascript
// Writes "Hello World" to the output stream.
document.write("Hello World");
```

</td>
</tr>

<tr>
<td><code>element.getAttribute()</code></td>
<td>Returns the value of the specified attribute. Takes one parameter: the attribute name whose value is to be returned.</td>
<td>

```html
// Retrieves the CSS style color blue
<div id="div1" style="color: blue"></div>

<script>
  var div1 = document.getElementById("div1").getAttribute("style");
</script>
```

</td>
</tr>

<tr>
<td><code>element.innerHTML</code></td>
<td>A property of the Element class that returns or alters contents of an HTML element as a text string.</td>
<td>

```html
// Changes the content of the div to "Hello World!"
<div id="div1">
  <p>Hello</p>
  <p>Hello</p>
</div>

<script>
  document.getElementById("div1").innerHTML = "<p>Hello World!</p>";
</script>
```

</td>
</tr>

<tr>
<td><code>element.removeAttribute()</code></td>
<td>A property of the Element class that removes all previously set inline CSS styles for a particular element. Takes one parameter: the attribute name that is being removed.</td>
<td>

```html
// Removes the CSS style color blue
<div id="div1" style="color: blue"></div>

<script>
  var div1 = document.getElementById("div1");
  div1.removeAttribute("style");
</script>
```

</td>
</tr>

<tr>
<td><code>element.setAttribute()</code></td>
<td>A property of the Element class that overwrites all previously set inline CSS styles for a particular element. Takes two parameters: the attribute name being set and the attribute value it is set to.</td>
<td>

```javascript
// In all elements named "theImage" sets the src attribute to "another.gif"
document.getElementById("theImage").setAttribute("src", "another.gif");
```

</td>
</tr>

<tr>
<td><code>element.style</code></td>
<td>A property of the Element class that returns or alters inline CSS. Syntax is <code>element.style.propertyName = value</code>.</td>
<td>

```html
// Changes the CSS style color from blue to red
<div id="div1" style="color: blue"></div>

<script>
  var div1 = document.getElementById("div1");
  div1.style.color = "red";
</script>
```

</td>
</tr>

<tr>
<td><strong>Error Objects</strong></td>
<td>Instance creates two properties about the error: <code>message</code> (description of the error) and <code>name</code> (identifies the type of error). Generic error plus 6 other core errors: <code>TypeError</code>, <code>RangeError</code>, <code>URIError</code>, <code>EvalError</code>, <code>ReferenceError</code>, <code>SyntaxError</code>. Error object can be extended to create custom error messages using the <code>throw</code> keyword.</td>
<td>

```javascript
// Catch statement defines a block of code to be executed if an error occurs in the try block.
catch (err) {
  document.getElementById("myfile").innerHTML = err.name;
}

// Creates custom error message
throw new Error("Only values 1-10 are permitted");
```

</td>
</tr>

<tr>
<td><strong>History Objects</strong></td>
<td>Part of the window object — contains the URLs visited by the user within a browser window. Exposes methods and properties to navigate back and forth through history and manipulate the history stack.</td>
<td>

```javascript
// Go back two pages if the history exists in the history list.
history.go(-2);
```

</td>
</tr>

<tr>
<td><code>insertBefore()</code></td>
<td>An HTML DOM method that, after creating an element, places a child element in the appropriate location before an existing child. Takes two parameters: the node object to insert and the existing node to insert before.</td>
<td>

```javascript
// Creates a new <li> element and places it before the first child of <ul>
let newLI = document.createElement("li");
newLI.innerText = "new Element";

let elementList = document.getElementById("thisList");
elementList.insertBefore(newLI, elementList.childNodes[0]);
```

</td>
</tr>

<tr>
<td><strong>Location Objects</strong></td>
<td>Part of the window object — contains information about the current URL.</td>
<td>

```javascript
// Returns the hostname property
let myhost = location.hostname;
```

</td>
</tr>

<tr>
<td><strong>Navigator Objects</strong></td>
<td>Part of the window object class in the DOM that represents the client Internet browser, also called the user agent. There is no standard for this object, so what it returns differs from browser to browser.</td>
<td>

```javascript
// Retrieves the name of the browser
var browsername = navigator.appName;
```

</td>
</tr>

<tr>
<td><code>onload()</code></td>
<td>A DOM event that starts a method when a page is loaded.</td>
<td>

```javascript
// Executes myFunction after MyHTMLPage has been loaded
document.getElementById("MyHTMLPage").onload = function() { myFunction };
```

</td>
</tr>

<tr>
<td><code>replaceChild()</code></td>
<td>After creating an element, this function replaces a child node with a new node.</td>
<td>

```javascript
// Creates a new node and replaces the second element in "thisList" with the word "blue"
let secondBullet = document.createTextNode("blue");
var myList = document.getElementById("thisList").childNodes[1];
myList.replaceChild(secondBullet, myList.childNodes[1]);
```

</td>
</tr>

<tr>
<td><strong>Screen Objects</strong></td>
<td>Part of the window object class in the DOM that can be used to return properties about the user's screen.</td>
<td>

```javascript
// Returns the height and width of the user's screen
var height = screen.height;
var width = screen.width;
```

</td>
</tr>

<tr>
<td><strong>Window Objects</strong></td>
<td>The DOM window object is at the top of the DOM hierarchy and serves as the global object. Everything in the DOM takes place in a window. The window object controls the environment that contains the document.</td>
<td>

```javascript
// Opens a new browser window with the specified URL
window.open("http://www.w3schools.com");
```

</td>
</tr>

<tr>
<td><code>window.open()</code></td>
<td>Opens a new window. First parameter is a path, URL, or empty string. Optional parameters include the window name, features (placement/dimensions), and a boolean replace value. The feature parameter is a comma-separated string of name-value pairs; the replace parameter is deprecated and may not be supported by modern browsers. Returns a reference to the new window object.</td>
<td>

```javascript
// Opens a new window to the IBM home page, width 600, height 800
let thisWindow = window.open("http://www.ibm.com", "myWindow", "width=600,height=800");
```

</td>
</tr>

<tr>
<td><code>window.scrollTo()</code></td>
<td>Scrolls to a particular place in a window. Parameters include the x-coordinate (left-most pixel) and y-coordinate (upper-most pixel).</td>
<td>

```javascript
// Scrolls the window to the pixel at coordinate (20, 200)
window.scrollTo(20, 200);
```

</td>
</tr>

<tr>
<td><strong>Wrapper Objects</strong></td>
<td>Primitive types can be converted to objects using wrapper objects. Same name as the primitive but starting with an uppercase letter. The <code>typeof</code> keyword returns a string indicating the data type of the operand.</td>
<td>

```javascript
// Enables use of properties/methods of the String class, e.g. .length
let n = new String("abc");

typeof "abc";            // Returns "string"
typeof new String("abc"); // Returns "object"
```

</td>
</tr>

</table>