# JavaScript String and Object Utility Methods

Strings and objects are among the most frequently used data types in JavaScript. Understanding their built-in utility methods and how they handle mutability helps you manipulate text and structured data safely.

## 1. Popular String Utility Methods

In JavaScript, strings are primitive values and are strictly **Immutable**. Every string method returns a new string (or another value like a boolean or array) without modifying the original string.

* **`trim()` (Immutable):** Removes whitespace from both ends of a string.
* **`toUpperCase()` / `toLowerCase()` (Immutable):** Converts the string to uppercase or lowercase.
* **`includes(substring)` (Immutable):** Returns `true` if the string contains the specified text, otherwise `false`.
* **`slice(start, end)` (Immutable):** Extracts a section of a string and returns it as a new string.
* **`split(separator)` (Immutable):** Splits a string into an array of substrings based on a separator.
* **`replace(search, replacement)` / `replaceAll()` (Immutable):** Returns a new string with matches replaced.

```javascript
const rawText = "  JavaScript Basics  ";

const cleaned = rawText.trim();               // "JavaScript Basics"
const upper = cleaned.toUpperCase();          // "JAVASCRIPT BASICS"
const hasScript = cleaned.includes("Script"); // true
const part = cleaned.slice(0, 10);            // "JavaScript"
const words = cleaned.split(" ");             // ["JavaScript", "Basics"]
const updated = cleaned.replace("Basics", "Fundamentals"); // "JavaScript Fundamentals"

console.log(rawText); // "  JavaScript Basics  " (original is unchanged)
console.log(updated); // "JavaScript Fundamentals"
```

## 2. Popular Object Utility Methods

Unlike strings, objects are **Mutable** by default. Some `Object` utility methods return new arrays or objects (immutable), while others modify an existing object directly (mutable).

* **`Object.keys(obj)` (Immutable):** Returns an array of an object's own enumerable property names.
* **`Object.values(obj)` (Immutable):** Returns an array of an object's own enumerable property values.
* **`Object.entries(obj)` (Immutable):** Returns an array of `[key, value]` pairs, which is useful for looping or sorting.
* **`Object.fromEntries(entries)` (Immutable):** Converts a list of `[key, value]` pairs back into a new object.
* **`Object.assign(target, source)` (Mutable on target):** Copies properties from one or more source objects into a target object, modifying the target in place. Passing an empty object `{}` as the target avoids mutating existing objects.
* **`Object.freeze(obj)` (Mutable on target):** Freezes an object in place so its properties cannot be added, removed, or changed.

```javascript
const player = { name: "Kiran", runs: 50, wickets: 2 };

// Immutable inspection and conversion
const keys = Object.keys(player);       // ["name", "runs", "wickets"]
const values = Object.values(player);   // ["Kiran", 50, 2]
const entries = Object.entries(player); // [["name", "Kiran"], ["runs", 50], ["wickets", 2]]
const rebuilt = Object.fromEntries(entries); // { name: "Kiran", runs: 50, wickets: 2 }

// Mutable: modifies target object directly
const target = { a: 1 };
Object.assign(target, { b: 2 });
console.log(target); // { a: 1, b: 2 }

// Mutable: freezes the object so further edits are ignored (or throw in strict mode)
const config = { port: 3000 };
Object.freeze(config);
config.port = 8080;
console.log(config.port); // 3000
```

## References

* [String - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
* [Object - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
* [Object.entries() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)
* [Object.fromEntries() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries)
* [Object.assign() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)
* [Object.freeze() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)
