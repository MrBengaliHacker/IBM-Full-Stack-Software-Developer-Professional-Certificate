# 6. Hands-on Lab: JavaScript - Browser Console

## Task 1 — Open the Browser Console

- The Chrome browser uses **V8**, Google's open-source high-performance JavaScript engine.

**Steps:**

1. Open a new, blank tab (`Ctrl + T` on Windows, `Command + T` on Mac).
2. Right-click anywhere on the blank tab and choose **Inspect** or **Inspect Element**.

<p align="left">
  <img src="../../images/inspect.png" width="250">
</p>

3. In the developer window, go to the **Console** tab — this is where commands are run.

<p align="left">
  <img src="../../images/console.png" width="750">
</p>

4. Clear any existing logs (optional, for a fresh start):

```javascript
clear()
// or, if unsupported:
console.clear()
```


## Task 2 — Running JavaScript Commands

### Printing to the Console

```javascript
console.log("Hello World!")
```
<p align="left">
  <img src="../../images/task2.1.png" width="550">
</p>
- The `undefined` value shown afterward means the command **doesn't return a value**.

### Creating Variables

```javascript
let num = 5
var mystr = "John"

console.log(num)
console.log(mystr)
```
<p align="left">
  <img src="../../images/task2.2.png" width="450">
</p>

- **`var`** — used when a variable should have **global scope**.
- **`let`** — used when a variable should have scope **within the block** where it's created.

### Creating a Constant

```javascript
const pi_val = 3.147
console.log(pi_val)
```

- **`const`** — used to declare variables whose values can **never change**.

### Defining a Function

```javascript
function printMyInput(user_input) {
    console.log("The parameter passed is " + user_input)
}

printMyInput(9)
printMyInput("John")
```

- `9` and `"John"` are the **input parameters** passed to `printMyInput`.

### ES6 Arrow Functions

```javascript
let printMyInputES6 = (user_input) => {
    console.log(user_input)
}

printMyInputES6(9)
printMyInputES6("John")
```

- **Arrow functions** provide a **shorthand** syntax for writing functions, introduced in **ES6**.

**Shortened form** (single parameter, single-line body — parentheses and braces omitted):

```javascript
let printMyInputES6Short = user_input => console.log(user_input)

printMyInputES6Short(9)
printMyInputES6Short("John")
```


## Task 3 — Operators, Conditions, Loops

### 1. Arithmetic Operators

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `**` | Exponentiation / power |
| `%` | Modulus (remainder after division) |

```javascript
console.log("5 + 3 = ", 5 + 3)
console.log("7 - 3 = ", 7 - 3)
console.log("8 * 2 = ", 8 * 2)
console.log("27 / 3 = ", 27 / 3)
console.log("4 to the power of 3 = ", 4 ** 3)
console.log("19 mod 4 = ", 19 % 4)
```

#### `+` for String Concatenation

- The `+` operator is also used for **string concatenation**.
- When `+` combines a **number and a string**, both are treated as strings and **concatenated** rather than added.
- Expressions are evaluated **left to right**.

```javascript
console.log("5 + 3 = ", 5 + 3)
console.log("5 + \"3\" = ", 5 + "3")
console.log("5 + 5 + \"3\" = ", 5 + 5 + "3")
console.log("\"3\" + 5 + 5 = ", "3" + 5 + 5)
console.log("5 + 5 + \"3\" + 5 = ", 5 + 5 + "3" + 5)
```

### 2. Assignment Operators

| Operator | Description |
|---|---|
| `=` | Assigns the value on the right to the variable on the left |
| `+=` | `tmp = tmp + val` |
| `-=` | `tmp = tmp - val` |
| `*=` | `tmp = tmp * val` |
| `/=` | `tmp = tmp / val` |
| `**=` | `tmp = tmp ** val` |
| `%=` | `tmp = tmp % val` |

```javascript
x = 5
console.log("Old value of x: ", x)
x += 3
console.log("New value of x: ", x)

y = 5
console.log("Old value of y: ", y)
y -= 3
console.log("New value of y: ", y)

a = 6
console.log("Old value of a: ", a)
a *= 3
console.log("New value of a: ", a)

b = 6
console.log("Old value of b: ", b)
b /= 3
console.log("New value of b: ", b)

c = 6
console.log("Old value of c: ", c)
c %= 3
console.log("New value of c: ", c)

d = 6
console.log("Old value of d: ", d)
d **= 3
console.log("New value of d: ", d)
```

### 3. Comparison Operators

| Operator | Description |
|---|---|
| `==` | Equal value (loose equality) |
| `===` | Equal value **and** equal type (strict equality) |
| `!=` | Not equal value |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

```javascript
// Checking equality of 5 (number) and 5 (string)
console.log("5=='5' ", 5 == '5')
console.log("5==='5' ", 5 === '5')
console.log("5===5 ", 5 === 5)

console.log("5 != 5 ", 5 !== 5)
console.log("5 != 6 ", 5 != 6)
console.log("5 != '5' ", 5 !== '5')

console.log("5 > 2 ", 5 > 2)
console.log("5 > 7 ", 5 > 7)
console.log("5 > 5 ", 5 > 5)

console.log("5 < 7 ", 5 < 7)
console.log("5 < 2 ", 5 < 2)
console.log("5 < 5 ", 5 < 5)

console.log("5 >= 5 ", 5 >= 5)
console.log("5 <= 5 ", 5 <= 5)
```

### 4. Logical Operators

| Operator | Description |
|---|---|
| `&&` | Returns `true` only if **both** conditions are true |
| `\|\|` | Returns `true` if **either** condition is true |
| `!` | Returns `true` if the condition is **not** met |

```javascript
var raining = false
var cloudy = true

console.log("It is raining: ", raining)
console.log("It is cloudy: ", cloudy)

console.log("It is raining AND cloudy: ", raining && cloudy)
console.log("It is raining OR cloudy: ", raining || cloudy)
console.log("It is not raining: ", !raining)
console.log("It is not cloudy: ", !cloudy)
```

#### Short-Circuit Evaluation

- The compiler **skips evaluating** sub-expressions in a compound statement once the overall value is determined.
- `exp1 && exp2` — does **not evaluate** `exp2` if `exp1` is `false` (result is already `false`).
- `exp1 || exp2` — does **not evaluate** `exp2` if `exp1` is `true` (result is already `true`).

```javascript
var chocolate = true
var candy = false

console.log("There is chocolate: ", chocolate)
console.log("There is candy: ", candy)

console.log("There is candy AND chocolate: ", chocolate && candy, " -- Only candy is evaluated")
console.log("There is chocolate OR candy: ", chocolate || candy, " -- Only chocolate is evaluated")
```

### 5. `if - else if - else` Conditional Statements

```javascript
// Accept input from the user. If it is a number, print the multiplication table.
// Otherwise, print the input and its length.

let user_input = prompt('Enter a value');

if (!user_input) {
    console.log("You did not input anything")
}
else if (isNaN(user_input)) {
    console.log("Your input is ", user_input)
    console.log("The length of your input is ", user_input.length)
}
else {
    console.log(user_input, " X 1 = ", user_input * 1)
    console.log(user_input, " X 2 = ", user_input * 2)
    console.log(user_input, " X 3 = ", user_input * 3)
    console.log(user_input, " X 4 = ", user_input * 4)
    console.log(user_input, " X 5 = ", user_input * 5)
    console.log(user_input, " X 6 = ", user_input * 6)
    console.log(user_input, " X 7 = ", user_input * 7)
    console.log(user_input, " X 8 = ", user_input * 8)
    console.log(user_input, " X 9 = ", user_input * 9)
    console.log(user_input, " X 10 = ", user_input * 10)
}
```

### 6. `switch-case` Statements

- Used to **replace multiple `if-else if`** conditions that check the **same variable**.
- After a matching case executes, control must explicitly **`break`** out of the switch block — otherwise, all subsequent cases execute until a `break` is found or the block ends.

```javascript
let user_input = prompt('Enter a number between 1 to 7');

if (isNaN(user_input) || user_input < 1 || user_input > 7) {
    console.log("Invalid input")
} else {
    user_input = parseInt(user_input)
    switch (user_input) {
        case 1: console.log("Sunday"); break;
        case 2: console.log("Monday"); break;
        case 3: console.log("Tuesday"); break;
        case 4: console.log("Wednesday"); break;
        case 5: console.log("Thursday"); break;
        case 6: console.log("Friday"); break;
        case 7: console.log("Saturday"); break;
        default: console.log("Invalid entry");
    }
}
```

### 7. Loops

#### `for` Loop

- Has an **initial value**, a **condition**, and an **increment**.

```javascript
let user_input = prompt('Enter a number');

if (!isNaN(user_input)) {
    for (let i = 0; i < 10; i++) {
        console.log(user_input, " X ", i, " = ", user_input * i)
    }
}
```

#### `while` Loop

- Has only a **condition** — the same type of expression as the second part of a `for` loop.

```javascript
// Finds the length of words entered by the user, until they choose to stop ('n')

let do_more = true

while (do_more) {
    let user_input = prompt('Enter a word');

    if (isNaN(user_input)) {
        console.log("Length of the word you entered is " + user_input.length)
    } else {
        console.log("You entered a number. Only words are allowed")
    }

    let should_continue = prompt("Do you want to continue. Press n to stop")

    if (should_continue === "n") {
        do_more = false
    }
}
```


## Task 4 — Collections

### 1. Arrays

- An **indexed collection** — index positions start from **`0`**.
- The **last index** is always **one less** than the array's length.

```javascript
let myArray = ["Jack", "Jill", 4, 5, true, "John"]

console.log(myArray[0]);
console.log(myArray[5]);
```

### 2. Iterating with `forEach`

- A special type of loop that executes for **each value** in the array.

```javascript
let myArray = ["Jack", "Jill", 4, 5, true, "John"]

myArray.forEach(element => {
    console.log(element)
})
```

### 3. `Object.entries()`

- A **generic method** usable with any collection object.
- Maps each **index position** to its **value**.

```javascript
let myArray = ["Jack", "Jill", 4, 5, true, "John"]

for (const [index, value] of Object.entries(myArray)) {
    console.log(index, " - ", value);
}
```

### 4. `Map` Objects

- Maps a **key** to a **value** — keys must be **unique**.
- Values can be a string, int, float, or any other valid JavaScript data type.
- Created with the **`new`** keyword.

```javascript
let myMap = new Map();

myMap.set("name", "John")   // key: "name", value: "John"
myMap.set("age", 22)        // key: "age", value: 22

myMap.forEach((val, key) => {
    console.log(key, " - ", val)
})
```