# JavaScript Data Types and Value Evaluation

JavaScript is a dynamically typed language. Variables are not fixed to a single data type, so understanding how values are stored, copied and compared helps prevent common bugs.

## 1. Different Data Types in JavaScript

JavaScript has two main categories of data types: primitive types and non-primitive (object) types.

### Primitive Data Types
* **String:** Represents text, such as `"Hello"`.
* **Number:** Represents integers and decimal numbers, such as `42` or `3.14`.
* **BigInt:** Represents whole numbers larger than the standard Number limit, such as `9007199254740991n`.
* **Boolean:** Represents a logical value, either `true` or `false`.
* **Undefined:** Represents a variable that has been declared but has not been assigned a value.
* **Null:** Represents the intentional absence of any value.
* **Symbol:** Represents a unique and immutable identifier.

### Non-Primitive Data Type
* **Object:** Stores collections of data and complex entities. Arrays and functions are also types of objects.

```javascript
const userName = "Kiran";        // String
const score = 95;                // Number
const isActive = true;           // Boolean
let pendingTask;                 // Undefined
const emptyValue = null;         // Null
const scores = [10, 20, 30];     // Object (Array)
const user = { name: "Kiran" };  // Object
```

## 2. Pass by Value and Pass by Reference

Primitive values are copied by value. Changing the copied variable does not affect the original variable.

```javascript
let a = 10;
let b = a;
b = 20;

console.log(a); // 10
console.log(b); // 20
```

Objects and arrays are copied by reference. Both variables point to the same memory location, so modifying one affects the other.

```javascript
const teamA = { points: 5 };
const teamB = teamA;
teamB.points = 10;

console.log(teamA.points); // 10
console.log(teamB.points); // 10
```

## 3. Difference Between null and undefined

* **undefined:** A variable has been declared, but JavaScript has not assigned it a value yet.
* **null:** A value explicitly assigned by a developer to indicate that a variable is intentionally empty.

```javascript
let result;
console.log(result); // undefined

let selectedItem = null;
console.log(selectedItem); // null

console.log(typeof undefined); // "undefined"
console.log(typeof null);      // "object"
```

## 4. Truthy and Falsy Values

In a boolean context, such as an `if` statement, JavaScript converts every value to either `true` (truthy) or `false` (falsy).

### The Falsy Values
* `false`
* `0`, `-0` and `0n`
* `""` (empty string)
* `null`
* `undefined`
* `NaN`

Every other value is truthy, including `"0"`, `"false"`, empty arrays `[]` and empty objects `{}`.

```javascript
if ("") {
  console.log("This will not run.");
}

if ([]) {
  console.log("Empty arrays are truthy, so this runs.");
}
```

## 5. Difference Between === and ==

* **Loose Equality (`==`):** Compares two values after converting them to a common type (type coercion). This can produce unexpected results.
* **Strict Equality (`===`):** Compares both the value and the data type without type conversion. Always prefer `===`.

```javascript
console.log(5 == "5");    // true
console.log(5 === "5");   // false
console.log(0 == false);  // true
console.log(0 === false); // false
```

## 6. Why Using value === undefined Is Better Than Using !value

Using `!value` checks whether a value is falsy, not just `undefined`. If a variable holds valid falsy data like `0`, `""`, or `false`, `!value` mistakenly treats it as missing.

```javascript
function printRuns(runs) {
  // Bad: treats 0 runs as missing
  if (!runs) {
    console.log("Using !runs: No data");
  }

  // Good: only triggers when runs is actually undefined
  if (runs === undefined) {
    console.log("Using === undefined: No data");
  } else {
    console.log("Runs scored:", runs);
  }
}

printRuns(0);
// Output:
// Using !runs: No data
// Runs scored: 0
```

## References

* [JavaScript data types and data structures - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
* [Equality comparisons and sameness - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)
* [Truthy - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)
* [Falsy - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)
* [null - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null)
* [undefined - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)
