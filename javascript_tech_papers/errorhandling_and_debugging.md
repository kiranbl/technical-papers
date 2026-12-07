# Error Handling and Debugging in JavaScript

Errors happen in every application, whether from invalid user input, missing files, or logic bugs. Handling errors cleanly and knowing how to trace them saves hours of troubleshooting.

## 1. Error Handling with try...catch and the Importance of catch

The `try...catch` statement lets you run risky code inside the `try` block and handle any runtime error inside the `catch` block without crashing the entire program.

The `catch` block is important because it allows you to:

* **Prevent sudden crashes:** Keep the rest of the application running when one operation fails.
* **Log useful details:** Record what went wrong so you can fix it later.
* **Provide fallback behavior:** Return a default value or show a clear message to the user.

Avoid leaving a `catch` block empty, because silently swallowing errors hides bugs.

```javascript
function parseUserData(jsonString) {
  try {
    return JSON.parse(jsonString);
  } catch (error) {
    console.error("Failed to parse JSON:", error.message);
    return null;
  }
}

const result = parseUserData("{ invalid json }");
console.log("Result:", result); // Result: null
```

## 2. Throwing Errors

You can use the `throw` statement to create custom errors when your code receives invalid input or reaches an unexpected state.

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero.");
  }
  return a / b;
}

try {
  console.log(divide(10, 0));
} catch (error) {
  console.error(error.message); // Cannot divide by zero.
}
```

## 3. Difference Between throw new Error("...") and throw "..."

* **`throw new Error("Error message here")`:** Creates an actual `Error` object with a `name`, `message` and a `stack` trace showing the exact file and line number where the error occurred. Always use this approach.
* **`throw "Error message here"`:** Throws a plain string. It does not generate a stack trace, making it much harder to find where the error originated.

```javascript
try {
  throw new Error("Invalid user ID");
} catch (error) {
  console.log(error.name);    // "Error"
  console.log(error.message); // "Invalid user ID"
  console.log(error.stack);   // Full stack trace with file and line numbers
}

try {
  throw "Invalid user ID";
} catch (error) {
  console.log(error.message); // undefined
  console.log(error.stack);   // undefined
}
```

## 4. Reading Error Messages and Tracing Stack Traces

When an error occurs, JavaScript prints the error type, the message and the stack trace (the sequence of function calls that led to the crash).

```text
TypeError: Cannot read properties of undefined (reading 'name')
    at getUserName (/home/kiran/app.js:4:15)
    at printProfile (/home/kiran/app.js:9:18)
    at Object.<anonymous> (/home/kiran/app.js:13:1)
```

How to read it:

1. **Error Type and Message:** `TypeError: Cannot read properties of undefined (reading 'name')` tells you that you tried to access `.name` on an `undefined` value.
2. **Top Frame:** `at getUserName (/home/kiran/app.js:4:15)` is the exact file (`app.js`), line (`4`) and column (`15`) where the crash happened.
3. **Call Chain:** Read downward to see which function (`printProfile` on line 9) called `getUserName` with bad data.

## 5. Console Methods

The `console` object provides more than just `console.log()`:

* **`console.log()`:** Prints general output for quick checks.
* **`console.error()`:** Prints error messages to stderr (often highlighted in red).
* **`console.warn()`:** Prints warning messages (often highlighted in yellow).
* **`console.info()`:** Prints informational messages.
* **`console.table()`:** Displays arrays or objects as a clean, readable table.

```javascript
const users = [
  { id: 1, name: "Kiran" },
  { id: 2, name: "Alex" },
];

console.info("Starting user check...");
console.warn("Cache is empty.");
console.error("Database connection failed.");
console.table(users);
```

## 6. Debugging Strategies

When code does not behave as expected, follow a structured process instead of guessing:

1. **Reproduce the bug consistently:** Identify the exact input that triggers the issue.
2. **Read the error and stack trace first:** Check the exact file and line number before changing code.
3. **Inspect intermediate values:** Print inputs and outputs before and after transformations, or use breakpoints in the VS Code debugger.
4. **Isolate the problem:** Test the failing function separately with a small sample input.
5. **Check types and edge cases:** Verify whether values are strings instead of numbers, `null`, `undefined`, or empty arrays.

## 7. Searching MDN (Mozilla Developer Network)

MDN Web Docs is the most reliable reference for JavaScript. To find answers quickly:

* **Prefix searches with `mdn`:** For example, search `mdn array reduce` or `mdn try catch`.
* **Check four key sections on every MDN page:** Syntax, Parameters, Return value and whether the method mutates the original data.
* **Test in the interactive examples:** Run and tweak the small code blocks at the top of MDN pages to verify behavior before using a method in your project.

## References

* [try...catch - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
* [throw - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/throw)
* [Error - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
* [console - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/console)
* [MDN Web Docs - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
