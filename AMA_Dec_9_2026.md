# AMA Questions and Answers - 9th December 2026. 

## 1. Kummari Amaresh: What is type conversion in JavaScript?
Type conversion means changing a value from one data type to another.

```javascript
Number("10"); // 10
String(25);   // "25"
```

## 2. Kuppireddy Sivashankara Reddy: Difference between `trim()` and `starttrim()`
There is no `starttrim()` method in JavaScript. The correct method is `trimStart()`.

- `trim()` removes spaces from both ends.
- `trimStart()` removes spaces from the beginning.

## 3. Manish Nalumachu: What is the full form of SQL?
SQL stands for **Structured Query Language**.

## 4. Masarpu Jyothish: What is the event loop in JavaScript?
The event loop handles asynchronous tasks and runs callbacks when the call stack is free.

## 5. Mohd Saad Shaikh: What happens if we access a property that does not exist?
JavaScript returns `undefined`.

```javascript
const user = {};
console.log(user.name); // undefined
```

## 6. Moyya Naveen: List any three object methods.
- `Object.keys()` – returns property names.
- `Object.values()` – returns property values.
- `Object.entries()` – returns key-value pairs.

## 7. Mudrakola Sai Pavan: What is function hoisting?
Function hoisting allows us to call a function declaration before it appears in the code.

## 8. Neha Sunil Magadum: What is recursion?
Recursion is when a function calls itself. It must have a condition to stop.

## 9. Palepu Veerababu: What is the use of `of` in JavaScript?
`of` is used in a `for...of` loop to get values from an array or string.

```javascript
for (const value of [10, 20, 30]) {
    console.log(value);
}
```

## 10. Parameswaran R: Difference between function declaration and function expression
- **Function declaration:** Defined using the `function` keyword. It can be called before its definition.
- **Function expression:** A function assigned to a variable. It can be called after the variable is initialized.

## 11. Pavan Kumar: What is optional chaining?
Optional chaining (`?.`) safely accesses a property. If the value is `null` or `undefined`, it returns `undefined` instead of an error.

## 12. Raghu B S: How do we check if a property is present in an object?
Use the `in` operator.

```javascript
const user = { name: "Anoop" };
console.log("name" in user); // true
```

## 13. Shakthivel: What is a higher-order function?
A higher-order function takes another function as an argument or returns a function.

## 14. Sunkara Prasanth: What are Promises?
A Promise represents the result of an asynchronous operation. It can be pending, fulfilled, or rejected.

## 15. Varad Rajesh Barbhai: What is scope chaining?
Scope chaining means JavaScript searches for a variable in the current scope and then in its outer scopes if it is not found.
