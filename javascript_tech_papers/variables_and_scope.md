# Variables and Scope in JavaScript

Understanding how variables are declared and where they can be accessed helps prevent accidental overwrites and makes JavaScript code easier to maintain.

## 1. Scopes in JavaScript

Scope determines where variables and functions are accessible in your program. JavaScript has three main types of scope:

* **Global Scope:** Variables declared outside any function or block. They can be accessed from anywhere in the file.
* **Function Scope:** Variables declared inside a function. They can only be accessed inside that function.
* **Block Scope:** Variables declared with `let` or `const` inside curly braces `{}` such as `if` statements or `for` loops. They only exist inside that block.

```javascript
const globalVar = "Accessible everywhere";

function checkScope() {
  const functionVar = "Only inside checkScope";

  if (true) {
    const blockVar = "Only inside this if block";
    console.log(globalVar);   // Accessible everywhere
    console.log(functionVar); // Only inside checkScope
    console.log(blockVar);    // Only inside this if block
  }

  // console.log(blockVar); // ReferenceError: blockVar is not defined
}

checkScope();
```

## 2. let, var and const

JavaScript provides three keywords to declare variables:

* **`var`:** Function-scoped, can be re-declared and can be reassigned. It is hoisted and initialized with `undefined`.
* **`let`:** Block-scoped, cannot be re-declared in the same scope and can be reassigned.
* **`const`:** Block-scoped, cannot be re-declared and cannot be reassigned. However, properties inside a `const` object or elements in a `const` array can still be modified.

```javascript
var city = "Bengaluru";
var city = "Mumbai"; // Allowed with var

let count = 1;
count = 2; // Allowed with let

const maxLimit = 100;
// maxLimit = 200; // TypeError: Assignment to constant variable

const user = { name: "Kiran" };
user.name = "Alex"; // Allowed because the object reference did not change
```

## 3. Why We Must Not Use var

Modern JavaScript avoids `var` because its behavior leads to subtle bugs:

* **No block scope:** A `var` declared inside an `if` block or `for` loop leaks outside the block.
* **Accidental re-declaration:** You can declare the same variable name twice in the same scope without getting an error.
* **Confusing hoisting:** Accessing a `var` before its declaration returns `undefined` instead of throwing an error, which hides mistakes.

```javascript
if (true) {
  var leaked = "I escaped the block";
}
console.log(leaked); // "I escaped the block"

console.log(score); // undefined (no error, hard to debug)
var score = 50;
```

Always use `const` by default and use `let` only when a variable needs to be reassigned.

## 4. Why Using Global Variables Is Bad

Declaring variables in the global scope is discouraged for several reasons:

* **Naming collisions:** Two different functions or files might use the same global variable name and overwrite each other.
* **Hard to debug:** Any part of the program can modify a global variable at any time, making it difficult to track where a value changed.
* **Poor reusability:** Functions that depend on global variables cannot be easily moved or tested on their own.

```javascript
// Bad: relies on a global variable
let total = 0;

function addBonus() {
  total = total + 10;
}

// Good: pass values as parameters and return the result
function calculateTotal(currentTotal, bonus) {
  return currentTotal + bonus;
}

const updatedTotal = calculateTotal(0, 10);
console.log(updatedTotal); // 10
```

## References

* [Grammar and types - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types)
* [let - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)
* [const - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)
* [var - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var)
* [Scope - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
