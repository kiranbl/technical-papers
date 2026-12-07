# JavaScript Functions Basics

Functions are reusable blocks of code designed to perform a specific task. Understanding how to declare them, pass arguments and handle return values is essential for writing clean JavaScript.

## 1. Different Ways of Declaring a Function

JavaScript supports three main ways to create a function:

* **Function Declaration:** Uses the `function` keyword followed by a name.
* **Function Expression:** Assigns a function to a variable.
* **Arrow Function:** A shorter ES6 syntax using `=>`.

```javascript
// Function Declaration
function add(a, b) {
  return a + b;
}

// Function Expression
const subtract = function (a, b) {
  return a - b;
};

// Arrow Function
const multiply = (a, b) => a * b;

console.log(add(4, 2));      // 6
console.log(subtract(4, 2)); // 2
console.log(multiply(4, 2)); // 8
```

## 2. Differences Between Named Functions and Anonymous Functions

* **Named Function:** Has an explicit identifier. It is easier to debug because its name appears in error stack traces and it can call itself recursively.
* **Anonymous Function:** Has no name. It is commonly used as a quick inline callback passed to methods like `map` or `setTimeout`.

```javascript
// Named function
function greetUser(name) {
  return "Hello, " + name;
}

// Anonymous function used as a callback
const numbers = [1, 2, 3];
const doubled = numbers.map(function (num) {
  return num * 2;
});

console.log(greetUser("Kiran")); // Hello, Kiran
console.log(doubled);            // [2, 4, 6]
```

## 3. Difference Between Arrow Functions and Regular Functions

Arrow functions are not just shorter syntax; they behave differently from regular functions in key ways:

* **Syntax:** Arrow functions allow implicit returns for single-line expressions without curly braces `{}`.
* **`this` Binding:** Regular functions have their own `this` value depending on how they are called. Arrow functions do not have their own `this`; they inherit it from the surrounding scope.
* **`arguments` Object:** Regular functions have access to the built-in `arguments` object. Arrow functions do not.
* **Constructors:** Regular functions can be called with `new` to create objects. Arrow functions cannot.

```javascript
const player = {
  name: "Kiran",
  regularGreet: function () {
    console.log("Regular:", this.name);
  },
  arrowGreet: () => {
    console.log("Arrow:", this.name);
  },
};

player.regularGreet(); // Regular: Kiran
player.arrowGreet();   // Arrow: undefined
```

## 4. Function Hoisting

Hoisting is JavaScript's behavior of moving declarations to the top of their scope before code execution.

* **Function Declarations** are fully hoisted, so you can call them before they appear in the file.
* **Function Expressions and Arrow Functions** are not hoisted in the same way. Calling them before their definition causes an error.

```javascript
console.log(sayHello()); // "Hello" (works due to hoisting)

function sayHello() {
  return "Hello";
}

// console.log(sayBye()); // ReferenceError: Cannot access 'sayBye' before initialization
const sayBye = () => "Bye";
```

## 5. What Happens When a Function Does Not Have a Return Statement

If a function does not include a `return` statement, or has an empty `return;`, JavaScript automatically returns `undefined`.

```javascript
function logMessage(text) {
  console.log(text);
}

const result = logMessage("Testing");
console.log(result); // undefined
```

## 6. Default Parameters

Default parameters allow you to set fallback values for function parameters when no argument is passed or when `undefined` is passed.

```javascript
function calculateTotal(price, taxRate = 0.1) {
  return price + price * taxRate;
}

console.log(calculateTotal(100));       // 110 (uses default 0.1)
console.log(calculateTotal(100, 0.2));  // 120 (uses provided 0.2)
```

## 7. Variable Number of Arguments Passed to Functions

When a function needs to accept any number of arguments, use **rest parameters (`...`)**. It collects all remaining arguments into a real array. Regular functions also have an older array-like `arguments` object, though rest parameters are preferred in modern JavaScript.

```javascript
function sumAll(...numbers) {
  let total = 0;
  for (const num of numbers) {
    total += num;
  }
  return total;
}

console.log(sumAll(1, 2));          // 3
console.log(sumAll(10, 20, 30, 40)); // 100
```

## References

* [Functions - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
* [Arrow function expressions - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
* [Hoisting - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)
* [Default parameters - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
* [Rest parameters - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)
