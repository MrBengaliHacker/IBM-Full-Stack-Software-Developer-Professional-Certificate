# Hands-on Lab: Adding JavaScript Interactivity to an HTML Page

In this lab, JavaScript is used to add interactivity and functionality to HTML pages.

The lab covers two practical examples:

- Validating a contact details form using JavaScript
- Adding JavaScript functionality to a Unit Conversion webpage

The Unit Conversion application allows users to convert:

- Celsius to Fahrenheit
- Kilograms to Pounds
- Kilometers to Miles


## Learning Objectives

After completing this lab, you will be able to:

1. Use JavaScript to add interactivity to an HTML webpage.

2. Access HTML elements using `document.getElementById()`.

3. Read values entered by users through form and input elements.

4. Validate user input using JavaScript conditions.

5. Use `onclick` events to execute JavaScript functions.

6. Perform mathematical calculations using JavaScript.

7. Dynamically update HTML input values using the `value` property.

8. Connect an external JavaScript file to an HTML document.

9. Create practical unit conversion functionality using JavaScript.

10. Understand how JavaScript interacts with the DOM.

---

## Part 1: Form Validation

The first example creates a simple contact details form containing:

- Name
- Email Address
- Submit button
- Reset button

JavaScript validates whether the Name and Email fields contain values before allowing the form submission.

## Code

```html
<!DOCTYPE html>
<html>

<head>
    <title>Contact Details</title>

    <script type="application/javascript">

        function checkdata() {

            // Create references to the input elements
            // that we want to validate
            var username = document.getElementById("name");
            var email_address = document.getElementById("email");

            // Check if the username field is empty
            if (username.value == "") {
                alert("Please enter the name");
                username.focus();
                return false;
            }

            // Check if the email field is empty
            if (email_address.value == "") {
                alert("Please enter the email");
                email_address.focus();
                return false;
            }

            // If all fields are valid
            return true;
        }

    </script>
</head>

<body>

    <h2>Enter your contact details:</h2>
    <br>

    <form id="form1" onsubmit="return checkdata()">

        <label for="name">Name:</label>
        <input type="text" id="name" name="name">

        <br><br>

        <label for="email">Email Address:</label>
        <input type="text" id="email" name="email">

        <br><br>

        <input type="submit" value="Submit">
        <input type="reset" value="Reset">

    </form>

</body>

</html>
```

## How Form Validation Works

- `document.getElementById()` obtains references to the Name and Email input elements.

- `.value` retrieves the value entered by the user.

- The `if` statement checks whether the input is empty.

- `alert()` displays an error message when required information is missing.

- `.focus()` places the cursor back into the invalid input field.

- `return false` prevents the form from being submitted.

- `return true` allows the form submission when the required fields contain data.

---

# Part 2: Unit Conversion using JavaScript

The second part adds JavaScript functionality to a Unit Conversion webpage.

The application contains three conversion sections:

1. Temperature Conversion
2. Weight Conversion
3. Distance Conversion

The JavaScript functions read values from input elements, perform calculations, and place the results into output fields.

## HTML Code

```html
<!DOCTYPE html>
<html>

<head>

    <title>Unit Conversions</title>

    <script src="script.js"></script>

</head>

<body>

    <section id="home">

        <header>
            <b>Unit Conversions</b>
        </header>

        <nav>

            <a href="#temperature">
                <button>Temperature</button>
            </a>

            <a href="#weight">
                <button>Weight</button>
            </a>

            <a href="#distance">
                <button>Distance</button>
            </a>

        </nav>

    </section>

    <div id="all-conversion-sections">

        <!-- Temperature -->

        <section id="temperature">

            <div id="tmp">

                <figure>

                    <img
                        src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/thermo.png"
                        width="200px"
                    />

                    <figcaption>
                        Celsius to Fahrenheit Conversion
                    </figcaption>

                </figure>

                <article>

                    <fieldset>

                        <legend>Temperature</legend>

                        <label for="celsius">
                            Celsius
                        </label>

                        <br>

                        <input
                            type="number"
                            id="celsius"
                        >

                        <br>

                        <button
                            id="temperature"
                            onclick="temperature()"
                        >
                            Convert
                        </button>

                        <br>

                        <input
                            type="number"
                            id="fahrenheit"
                        >

                        <br>

                        <label for="fahrenheit">
                            Fahrenheit
                        </label>

                    </fieldset>

                </article>

                <aside>
                    To convert Celsius to Fahrenheit:
                    (C × 9/5) + 32
                </aside>

            </div>

        </section>


        <!-- Weight -->

        <section id="weight">

            <div id="wgt">

                <figure>

                    <img
                        src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/weight.png"
                        width="200px"
                    />

                    <figcaption>
                        Kilogram to Pound Conversion
                    </figcaption>

                </figure>

                <article>

                    <fieldset>

                        <legend>Weight</legend>

                        <label for="kilo">
                            Kilograms
                        </label>

                        <br>

                        <input
                            type="number"
                            id="kilo"
                        >

                        <br>

                        <button
                            id="weight"
                            onclick="weight()"
                        >
                            Convert
                        </button>

                        <br>

                        <input
                            type="number"
                            id="pounds"
                        >

                        <br>

                        <label for="pounds">
                            Pounds
                        </label>

                    </fieldset>

                </article>

                <aside>
                    To convert kilograms to pounds:
                    KG × 2.2
                </aside>

            </div>

        </section>


        <!-- Distance -->

        <section id="distance">

            <div id="dst">

                <figure>

                    <img
                        src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/speedo.png"
                        width="200px"
                    />

                    <figcaption>
                        Kilometer to Mile Conversion
                    </figcaption>

                </figure>

                <article>

                    <fieldset>

                        <legend>Distance</legend>

                        <label for="km">
                            Kilometers
                        </label>

                        <br>

                        <input
                            type="number"
                            id="km"
                        >

                        <br>

                        <button
                            id="distance"
                            onclick="distance()"
                        >
                            Convert
                        </button>

                        <br>

                        <input
                            type="number"
                            id="miles"
                        >

                        <br>

                        <label for="miles">
                            Miles
                        </label>

                    </fieldset>

                </article>

                <aside>
                    To convert kilometers to miles:
                    KM × 0.62137
                </aside>

            </div>

        </section>

    </div>

    <div id="go-home">

        <a href="#home">

            <img
                src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/home.svg"
            />

        </a>

    </div>

    <footer>
        Learn more about HTML as a part of the
        IBM Fullstack Cloud Developer Certification
    </footer>

</body>

</html>
```

---

# JavaScript Code

Create a separate `script.js` file and connect it to the HTML using:

```html
<script src="script.js"></script>
```

```javascript
function temperature() {

    // Convert Celsius to Fahrenheit
    // Formula: (C × 9/5) + 32

    var c = document.getElementById("celsius").value;

    var f = (c * 9 / 5) + 32;

    document.getElementById("fahrenheit").value = f;
}


function weight() {

    // Convert Kilograms to Pounds
    // Formula: KG × 2.2

    var kg = document.getElementById("kilo").value;

    var p = kg * 2.2;

    document.getElementById("pounds").value = p;
}


function distance() {

    // Convert Kilometers to Miles
    // Formula: KM × 0.62137

    var km = document.getElementById("km").value;

    var m = km * 0.62137;

    document.getElementById("miles").value = m;
}
```

---

# Key Takeaways

- JavaScript can make static HTML pages interactive.

- `document.getElementById()` is used to access HTML elements.

- `.value` is used to read and update input values.

- `onclick` connects a button click with a JavaScript function.

- JavaScript can perform calculations using values entered by users.

- `alert()` can be used to display validation messages.

- `focus()` can return the cursor to an invalid input field.

- `return false` can prevent form submission when validation fails.

- External JavaScript files can be connected using the `<script>` tag.

- DOM manipulation allows JavaScript to read and modify webpage content.
