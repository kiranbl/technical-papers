# Modern JavaScript Syntax and CommonJS Modules

Modern JavaScript (ES6 and later) introduced syntax features that make working with strings, arrays and objects much cleaner. In Node.js, CommonJS modules let you split your code into separate, reusable files.

## 1. Spread Operator

The spread operator (`...`) expands an array or object into individual elements or properties. It is commonly used to create shallow copies or merge data without mutating the original values.

```javascript
// Copying and merging arrays
const frontend = ["HTML", "CSS"];
const fullStack = [...frontend, "JavaScript", "Node.js"];
console.log(fullStack); // ["HTML", "CSS", "JavaScript", "Node.js"]

// Copying and updating objects
const baseConfig = { host: "localhost", port: 3000 };
const prodConfig = { ...baseConfig, port: 8080 };
console.log(prodConfig); // { host: "localhost", port: 8080 }
```

## 2. Template Literals

Template literals use backticks (`` ` ``) instead of single or double quotes. They allow embedded expressions using `${}` and support multi-line strings without needing `\n`.

```javascript
const userName = "Kiran";
const completedTasks = 8;

const summary = `Hello ${userName},
You have completed ${completedTasks} tasks today.`;

console.log(summary);
```

## 3. Destructuring

Destructuring lets you unpack values from arrays or properties from objects into distinct variables in a single line.

```javascript
// Array destructuring
const scores = [95, 88, 76];
const [first, second] = scores;
console.log(first, second); // 95 88

// Object destructuring
const developer = { name: "Kiran", role: "Software Engineer", city: "Bengaluru" };
const { name, role } = developer;
console.log(name, role); // Kiran Software Engineer
```

## 4. Importing and Exporting Modules Using require and module.exports

In Node.js (CommonJS), every file is treated as a separate module. You expose functions or data using `module.exports` and bring them into another file using `require()`.

* **Exporting (`mathUtils.js`):** Assign a single function or an object containing multiple functions to `module.exports`.
* **Importing (`app.js`):** Call `require()` with the relative file path to load the exported values.

```javascript
// File: mathUtils.js
function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

module.exports = { add, multiply };
```

```javascript
// File: app.js
const { add, multiply } = require("./mathUtils");

console.log(add(5, 3));      // 8
console.log(multiply(5, 3)); // 15
```

## References

* [Spread syntax (...) - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
* [Template literals - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
* [Destructuring assignment - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
* [CommonJS modules - Node.js Documentation](https://nodejs.org/api/modules.html)
