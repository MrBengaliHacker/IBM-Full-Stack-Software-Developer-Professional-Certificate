# Hands-on Lab: Creating a Simple Web page

You are a web developer who has been approached by the fan club for IBM founder, Thomas J. Watson Sr., to create a web page for them.

In this lab, we'll create a web page with details of Mr. Watson.

## Objectives
After this exercise, you will be able to do the following:

1. Create a new HTML document
2. Specify the DOCTYPE
3. Add the head and body elements
4. Add a title
5. Add a heading
6. Add a paragraph
7. Add an image
8. Create a list of items
9. Add a table of data
10. Add links to other pages
11. Add feedback form to collect user input

---

## Code

```html
<!DOCTYPE html>
<html>
<head>
    <title>Thomas J. Watson Sr -  Fan Page</title>
</head>
<body>
    <h1>Thomas J. Watson</h1>
    <img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Thomas_J_Watson_Sr.jpg" width="300" height="300">

    <p>Thomas J. Watson, Sr. is the American industrialist, who built the International Business Machines Corporation (<a href="https://www.ibm.com">IBM</a>) into the largest manufacturer of electric typewriters and data-processing equipment in the world.
    </p>
    <ul>
        <li>In 1939, he received an honorary degree in Doctor of Commercial Science from Oglethorpe University. </li>
        <li>In 1940s, Watson was on the national executive board of the Boy Scouts of America. </li>
        <li>Watson served as a trustee of Columbia University from June 6, 1933, until his death. </li>
        <li>He was posthumously inducted into the Junior Achievement U.S. Business Hall of Fame in 1990.</li>
    </ul>   
    
    <h1>IBM Growth Over Years: </h1>
    <table>
        <tr>
            <th>Year </th>
            <th>No. of Employees </th>
            <th>Gross Income (In m$) </th>
        </tr>
        <tr>
            <td>1925</td>
            <td>3698</td>
            <td>13</td>
        </tr>
        <tr>
            <td>1930</td>
            <td>6346</td>
            <td>19 </td>
        </tr>
        <tr>
            <td>1935</td>
            <td>8651</td>
            <td>21</td>
        </tr>
        
    </table>

    <h2>Insights Submission Form</h2>
    <form action="/submit-feedback" method="POST">
        <fieldset>
            <legend>Your Insights About Thomas J. Watson Are Valued</legend>
    
            <!-- Name Field -->
            <label for="name">Name:</label><br>
            <input type="text" id="name" name="name" placeholder="Enter your name" required><br><br>
    
            <!-- Email Field -->
            <label for="email">Email:</label><br>
            <input type="email" id="email" name="email" placeholder="Enter your email" required><br><br>
    
            <!-- Comments Field -->
            <label for="comments">Comments:</label><br>
            <textarea id="comments" name="comments" rows="4" cols="50" placeholder="Share your thoughts about Thomas J. Watson"></textarea><br><br>
    
            <!-- Submit Button -->
            <button type="submit">Submit</button>
        </fieldset>
    </form>

</body>
</html>
```
---

## Live Result

<p align="left">
  <img src="../images/lab1.png" width="1080">
</p>