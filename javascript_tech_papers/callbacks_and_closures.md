# Callbacks and Closures in JavaScript

In JavaScript, functions are first-class citizens. This means you can store them in variables, pass them as arguments to other functions and return them from functions. Two core patterns built on this behavior are callbacks and closures.

## 1. Passing Functions to Other Functions and Invoking Them on Demand

A function passed as an argument to another function is called a **callback function**. The receiving function is called a **higher-order function** and it decides when and how to invoke the callback.

Callbacks make code reusable because you can separate the main logic from the specific action you want to run.

* **Synchronous callbacks:** Executed immediately inside the receiving function (for example, `Array.prototype.map`).
* **Asynchronous callbacks:** Executed later when an event finishes (for example, `setTimeout` or reading a file).

```javascript
function performOperation(a, b, operation) {
  return operation(a, b);
}

function add(x, y) {
  return x + y;
}

function multiply(x, y) {
  return x * y;
}

console.log(performOperation(5, 3, add));      // 8
console.log(performOperation(5, 3, multiply)); // 15
```

You can also invoke a callback conditionally on demand:

```javascript
function processUser(name, onComplete) {
  console.log("Processing user:", name);

  if (typeof onComplete === "function") {
    onComplete(name);
  }
}

processUser("Kiran", (userName) => {
  console.log("Done processing:", userName);
});
```

## 2. Closures

A **closure** is created when an inner function remembers and continues to access variables from its outer function's scope, even after the outer function has finished executing.

Closures are useful for:

* **Data privacy:** Keeping variables hidden from the outside scope so they can only be modified through specific functions.
* **Maintaining state:** Preserving values between function calls without using global variables.

```javascript
function createCounter() {
  let count = 0;

  return function increment() {
    count = count + 1;
    return count;
  };
}

const counterA = createCounter();
console.log(counterA()); // 1
console.log(counterA()); // 2
console.log(counterA()); // 3

const counterB = createCounter();
console.log(counterB()); // 1 (independent state)
```

In this example, `createCounter` finishes running as soon as it returns `increment`. However, `counterA` still has access to its own private `count` variable because of the closure.

## References

* [First-class Function - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function)
* [Callback function - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)
* [Closures - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
