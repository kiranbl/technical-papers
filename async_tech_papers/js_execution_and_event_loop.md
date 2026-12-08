# JavaScript Execution, Asynchronous Code and the Event Loop

JavaScript is a single-threaded language, meaning it can execute only one operation at a time on its main thread. Understanding how JavaScript runs code, handles asynchronous tasks and coordinates them through the event loop is essential before learning Promises.

## 1. How JavaScript Executes Code

When the JavaScript engine runs a script, it creates an **Execution Context** and tracks function calls using the **Call Stack**.

### Execution Context Phases
1. **Creation Phase:** The engine scans the code and allocates memory. Function declarations are stored completely, `var` variables are initialized as `undefined` and `let` or `const` variables remain uninitialized until their line runs.
2. **Execution Phase:** The engine runs the code line by line, assigns values to variables and invokes functions.

### The Call Stack
The Call Stack is a Last-In, First-Out (LIFO) structure. When a function is called, it is pushed onto the stack. When it returns, it is popped off the stack.

```javascript
function greet(name) {
  return "Hello, " + name;
}

function start() {
  const message = greet("Kiran");
  console.log(message);
}

start();
// Stack order: Global -> start() -> greet() -> pops greet() -> pops start()
```

## 2. Difference Between Synchronous and Asynchronous Code

* **Synchronous (Sync) Code:** Executes line by line in exact order. Each operation must finish before the next one starts. A slow task blocks the entire program.
* **Asynchronous (Async) Code:** Starts a time-consuming task (such as a timer or network request) and moves on to the next line immediately without waiting. The result is handled later when the task finishes.

```javascript
// Synchronous example
console.log("Task 1");
console.log("Task 2");
console.log("Task 3");

// Asynchronous example
console.log("Start");

setTimeout(() => {
  console.log("Async task finished after 1 second");
}, 1000);

console.log("End");
// Output: Start -> End -> Async task finished after 1 second
```

## 3. Ways to Make Code Asynchronous

JavaScript provides three main patterns to write asynchronous code:

* **Callbacks:** Passing a function to an async Web API like `setTimeout` to run once the task completes.
* **Promises:** Using objects that represent a future value, consumed with `.then()` and `.catch()`.
* **Async / Await:** Modern syntax built on top of Promises that makes asynchronous code look and read like synchronous code.

```javascript
// 1. Callback
setTimeout(() => {
  console.log("Done with callback");
}, 500);

// 2. Promise
Promise.resolve("Done with Promise").then((result) => {
  console.log(result);
});

// 3. Async / Await
async function runTask() {
  const result = await Promise.resolve("Done with async/await");
  console.log(result);
}
runTask();
```

## 4. What Are Web Browser APIs?

The JavaScript engine itself (such as V8) only handles synchronous execution, memory and the Call Stack. **Web Browser APIs** are extra features provided by the browser environment that allow JavaScript to perform asynchronous and external tasks.

Common Web Browser APIs include:

* **Timers:** `setTimeout()` and `setInterval()`
* **Network Requests:** `fetch()`
* **DOM Events:** `addEventListener()` for clicks, typing and scrolling
* **Storage:** `localStorage` and `sessionStorage`

```javascript
// setTimeout is provided by the Web Browser API, not the JS engine itself
setTimeout(() => {
  console.log("Timer handled by Web Browser API");
}, 1000);
```

## 5. What Is the Event Loop?

The **Event Loop** is the mechanism that allows single-threaded JavaScript to perform non-blocking asynchronous operations. It coordinates four parts:

1. **Call Stack:** Runs synchronous JavaScript code.
2. **Web Browser APIs:** Run asynchronous tasks in the background.
3. **Microtask Queue:** Holds high-priority callbacks from resolved Promises (`.then()`, `.catch()`, `.finally()`).
4. **Callback Queue (Task Queue):** Holds lower-priority callbacks from `setTimeout`, `setInterval` and DOM events.

Whenever the **Call Stack is completely empty**, the Event Loop first runs all tasks waiting in the **Microtask Queue** and then moves the next task from the **Callback Queue** onto the Call Stack.

```javascript
console.log("1. Sync Start");

setTimeout(() => {
  console.log("2. Callback Queue (setTimeout)");
}, 0);

Promise.resolve().then(() => {
  console.log("3. Microtask Queue (Promise)");
});

console.log("4. Sync End");
```

Output:

```text
1. Sync Start
4. Sync End
3. Microtask Queue (Promise)
2. Callback Queue (setTimeout)
```

## References

* [The event loop - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)
* [Introducing asynchronous JavaScript - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Introducing)
* [Introduction to web APIs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Client-side_APIs/Introduction)
* [Call stack - MDN Web Docs Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack)
* [In depth: Microtasks and the JavaScript runtime environment - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide/In_depth)
