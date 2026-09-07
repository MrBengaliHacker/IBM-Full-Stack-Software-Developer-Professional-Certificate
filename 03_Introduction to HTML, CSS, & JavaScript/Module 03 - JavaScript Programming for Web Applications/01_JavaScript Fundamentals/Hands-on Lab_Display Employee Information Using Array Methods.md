# Hands-on Lab: Employee Management System using JavaScript Array Methods

In this lab, you will create a simple **Employee Management System** using HTML and JavaScript. The application allows users to display employee information, calculate total salaries, filter employees by department, find an employee by ID, and search for an employee based on their specialization.

The lab demonstrates how JavaScript array methods such as `map()`, `reduce()`, `filter()`, and `find()` can be used to manage and display employee data dynamically on a webpage.

## Learning Objectives

After completing this lab, you will be able to:

1. Create an interactive webpage using HTML and JavaScript.
2. Use JavaScript functions to handle button click events.
3. Use the `map()` method to generate and display employee information.
4. Use the `reduce()` method to calculate the total salaries of employees.
5. Use the `filter()` method to find employees belonging to a specific department.
6. Use the `find()` method to search for an employee by their ID.
7. Dynamically update HTML content using `document.getElementById()` and `innerHTML`.
8. Work with arrays of objects containing employee information.
9. Search employee records based on their specialization.

---

## HTML Code

```html
<!DOCTYPE html>
<html>
<head>
  <title>Employee Management System</title>
</head>
<body>
   <h1>Employee Management System</h1>

  <div>
    <button onclick="displayEmployees()">Display Employees</button>
    <button onclick="calculateTotalSalaries()">Calculate Total Salaries</button>
    <button onclick="displayHREmployees()">Display HR Employees</button>
    <button onclick="findEmployeeById(2)">Find Employee by ID 2</button>
    <button onclick="findEmployeeBySpecialization('Javascript')">Find Employee by Specialization</button>
  </div>

 <div id="employeesDetails"></div>
<script src="./employee_details.js"></script>
</body>
</html>

```

### HTML Explanation

- The `<h1>` element displays the title of the application.
- Each `<button>` uses the `onclick` attribute to call a JavaScript function.
- `displayEmployees()` displays all employees.
- `calculateTotalSalaries()` calculates the total salary of all employees.
- `displayHREmployees()` displays employees from the HR department.
- `findEmployeeById(2)` searches for the employee whose ID is `2`.
- `findEmployeeBySpecialization('Javascript')` searches for an employee based on specialization.
- The `<div id="employeesDetails">` is used to dynamically display employee information.
- The `<script>` tag connects the HTML file with the external JavaScript file.

---

## JavaScript Code

```javascript
const employees = [
    {
        id: 1,
        name: 'John Doe',
        age: 30,
        department: 'IT',
        salary: 50000,
        specialization: 'Javascript'
    },
    {
        id: 2,
        name: 'Alice Smith',
        age: 28,
        department: 'HR',
        salary: 45000,
        specialization: 'Python'
    },
    {
        id: 3,
        name: 'Bob Johnson',
        age: 35,
        department: 'Finance',
        salary: 60000,
        specialization: 'Java'
    }
];

// Function to display all employees
function displayEmployees() {
    const totalEmployees = employees
        .map(employee => 
          `<p>${employee.id}: ${employee.name} - ${employee.department} - ${employee.salary}</p>`
        )
        .join('');
    document.getElementById('employeesDetails').innerHTML = totalEmployees;
}

// Function to calculate total salaries
function calculateTotalSalaries() {
    const totalSalaries = employees.reduce(
      (acc, employee) => acc + employee.salary, 0
    );
    alert(`Total Salaries: ${totalSalaries}`);
}

// Function to display HR employees
function displayHREmployees() {
    const hrEmployees = employees.filter(
      employee => employee.department === 'HR'
    );
    const hrEmployeesDisplay = hrEmployees.map(employee => 
      `<p>${employee.id}: ${employee.name} - ${employee.department} - ${employee.salary}</p>`
    ).join('');
    document.getElementById('employeesDetails').innerHTML = hrEmployeesDisplay;
}

// Function to find an employee by ID
function findEmployeeById(employeeId) {
    const foundEmployee = employees.find(employee => employee.id === employeeId);
    if (foundEmployee) {
      document.getElementById('employeesDetails').innerHTML =`<p>${foundEmployee.id}: ${foundEmployee.name} - ${foundEmployee.department} - ${foundEmployee.salary}</p>`;
    }
    else{
      document.getElementById('employeesDetails').innerHTML = 'no employee has been found with this ID';
    }
}
```

---

## JavaScript Concepts Used

### `map()`

The `map()` method is used to create a new array containing formatted HTML strings for each employee.

```javascript
employees.map(employee =>
    `<p>${employee.id}: ${employee.name}</p>`
);
```

It is useful when we want to transform every element of an array.

### `reduce()`

The `reduce()` method is used to calculate the total salary of all employees.

```javascript
employees.reduce(
    (acc, employee) => acc + employee.salary,
    0
);
```

The accumulator starts at `0` and continuously adds each employee's salary.

For the given employees:

```text
50000 + 45000 + 60000 = 155000
```

**Output:**

```text
Total Salaries: 155000
```

### `filter()`

The `filter()` method is used to select employees whose department is `HR`.

```javascript
employees.filter(
    employee => employee.department === 'HR'
);
```

**Output:**

```text
2: Alice Smith - HR - 45000
```

### `find()`

The `find()` method returns the first employee that matches a condition.

```javascript
employees.find(
    employee => employee.id === employeeId
);
```

For example, searching for employee ID `2` returns:

```text
2: Alice Smith - HR - 45000
```

---

## Practice Task: Find Employee by Specialization

As an extension to the employee management system, an additional `specialization` property is added to each employee object.

For example:

```javascript
{
    id: 1,
    name: 'John Doe',
    age: 30,
    department: 'IT',
    salary: 50000,
    specialization: 'Javascript'
}
```

A new button is added to search for an employee based on their specialization:

```html
<button onclick="findEmployeeBySpecialization('Javascript')">
    Find by Specialization JavaScript
</button>
```

The corresponding JavaScript function uses the `find()` method:

```javascript
function findEmployeeBySpecialization(employeeSpecialization) {
    const foundEmployee = employees.find(
        employee => employee.specialization === employeeSpecialization
    );

    if (foundEmployee) {
        document.getElementById('employeesDetails').innerHTML =
            `<p>${foundEmployee.id}: ${foundEmployee.name} - ${foundEmployee.department} - ${foundEmployee.specialization}</p>`;
    } else {
        document.getElementById('employeesDetails').innerHTML =
            'No employee has been found with this specialization';
    }
}
```

When searching for `Javascript`, the result is:

```text
1: John Doe - IT - Javascript
```

---

## Live Result

<p align="left">
  <img src="../../images/lab3.png" width="1080">
</p>