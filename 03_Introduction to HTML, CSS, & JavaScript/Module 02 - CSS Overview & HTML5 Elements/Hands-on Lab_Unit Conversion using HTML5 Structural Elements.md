# Hands-on Lab: Unit Conversion using HTML5 Structural Elements

In this lab, you will be creating a simple web page Unit Converter application that converts metric units to imperial units. The page will be divided into three sections, each of which will do one of the following:
- Convert temperature from Celsius to Fahrenheit
- Convert weight from Kilograms to Pounds
- Convert distance from Kilometers to Miles

## Learning Objectives

1. Create a basic application structure using HTML Tags
2. Use `<header>` and `<nav>` tags to highlight important information at the top of an HTML page
3. Use the `<article>` tag to create articles within an HTML Page
4. Use the `<section>` tag to split the page into logical sections
5. Use `<figure>` and `<figcaption>` tags to add an image along with an appropriate caption
6. Use the `<footer>` tag to include information at the bottom of the page
7. Use the `<aside>` tag to provide information that is related to the application, but doesn't impact the application.

## Code

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- This is your page title that appears on the browser window or tab -->
    <title>Unit Conversions</title>
  </head>
  <body>
    <section id="home">
        <!-- This is the main heading -->
        <header><b>Unit Conversions</b></header>
        <nav>
            <!-- Button for redirecting users to the temperature section -->
            <a href="#temperature"><button>Temperature</button></a>
            <!-- Button for redirecting users to the weight section -->
            <a href="#weight"><button>Weight</button></a>
            <!-- Button for redirecting users to the distance section -->
            <a href="#distance"><button>Distance</button></a>
        </nav>
    </section>

    <div id="all-conversion-sections">
        <!-- This will have the conversion sections for Temperature, Weight, and Distance -->
      
        <section id="temperature">
            <!-- Temperature conversion section -->
            <div id="tmp">
                <figure>
                    <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/thermo.png" width="200px"/>
                    <figcaption>Celsius to Fahrenheit Conversion</figcaption>
                </figure>

                <article>
                    <!-- This contains the specific elements for temperature conversion -->
                    <fieldset>
                        <legend>Temperature</legend>
                        <!-- Label for Temperature input -->
                        <label for="celsius">Celsius</label> <br/>

                        <input type="number" id="celsius"> <br/>

                      
                        <!-- The conversion button -->
                        <button id="temperature"> Convert </button> <br/>

                      
                        <!-- Label for Temperature output -->
                        <input type="number" id="fahrenheit"> <br/>

                        <label for="fahrenheit">Fahrenheit</label>
                    </fieldset>
                </article>

                <aside>
                    To convert celsius to fahrenheit yourself, use this formula replacing the `C` with your temperature in celsius: (C × 9/5) + 32
                </aside>
            </div>
        </section>

        <section id="weight">
            <!-- Weight conversion section -->
            <div id="wgt">
              <figure>
                <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/weight.png" width="200px"/>
                <figcaption>Kilogram to Pound Conversion</figcaption>
              </figure>
          
              <article>
                <!-- This contains the specific elements for weight conversion -->
                <fieldset>
                    <legend>Weight</legend>
                    <!-- Label for Weight input -->
                    <label for="kilo">Kilograms</label> <br/>

                    <input type="number" id="kilo"> <br/>

            
                    <!-- The conversion button -->
                    <button id="weight"> Convert </button> <br/>

            
                    <!-- Label for Weight output -->
                    <input type="number" id="pounds"> <br/>

                    <label for="pounds">Pounds</label>
                </fieldset>
              </article>
          
              <aside>
                To convert kilograms to pounds yourself, use this formula replacing the `kg` with your weight in kilograms: kg x 2.205
              </aside>
            </div>
        </section>

        <section id="distance">
            <!-- Distance conversion section -->
            <div id="dst">
              <figure>
                <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/speedo.png" width="200px"/>
                <figcaption>Kilometer to Mile Conversion</figcaption>
              </figure>
          
              <article>
                <!-- This contains the specific elements for distance conversion -->
                <fieldset>
                    <legend>Distance</legend>
                    <!-- Label for Distance input -->
                    <label for="km">Kilometers</label> <br/>

                    <input type="number" id="km"> <br/>

                    <!-- The conversion button -->
                    <button id="distance"> Convert </button> <br/>

                    <!-- Label for Distance output -->
                    <input type="number" id="miles"> <br/>

                    <label for="miles">Miles</label>
                </fieldset>
              </article>

              <aside>
                To convert kilometers to miles yourself, use this formula replacing the `km` with your distance in kilometers: km &divide; 1.609
              </aside>
            </div>
        </section>
    </div>

    <div id="go-home">
        <a href="#home">
            <img src="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-CD0101EN-SkillsNetwork/labs/Theia%20Labs/02%20-%20HTML5%20Elements/images/home.svg"/>
        </a>
    </div>

    <footer>Learn more about HTML as a part of the IBM Fullstack Cloud Developer Certification</footer>
  </body>
</html>
```

## Live Result

<p align="left">
  <img src="../images/lab2.png" width="1080">
</p>