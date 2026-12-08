# Promise Chaining and Error Handling in JavaScript

Promise chaining allows you to run multiple asynchronous operations in sequence without nesting callbacks. Pairing chains with proper error handling ensures your application stays predictable and does not crash unexpectedly.

## 1. Chaining Promises Using .then() and Consuming Multiple Promises

Every call to `.then()` returns a new Promise. This allows you to chain multiple `.then()` blocks together, passing the return value of one step directly into the next step.

To consume multiple asynchronous promises in sequence, return the next Promise inside `.then()`. The chain automatically waits for that returned Promise to settle before moving on.

```javascript
function getUser(userId) {
  return Promise.resolve({ id: userId, name: "Kiran" });
}

function getOrders(user) {
  return Promise.resolve(["Laptop", "Keyboard"]);
}

getUser(101)
  .then((user) => {
    console.log("User:", user.name);
    return getOrders(user); // Returns a new Promise
  })
  .then((orders) => {
    console.log("Orders:", orders);
    return orders.length; // Returns a plain value wrapped in a Promise
  })
  .then((count) => {
    console.log("Total items:", count);
  });
```

## 2. Handling Errors with .catch() and Using .finally()

* **`.catch()`:** Handles any rejection or error that happens in the Promise chain above it.
* **`.finally()`:** Runs after the Promise settles, whether it was fulfilled or rejected. It is ideal for cleanup tasks such as hiding a loading spinner or closing a connection.

```javascript
function fetchData(shouldFail) {
  return new Promise((resolve, reject) => {
    if (shouldFail) {
      reject(new Error("Network request failed."));
    } else {
      resolve("Data loaded");
    }
  });
}

fetchData(true)
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.error("Caught error:", error.message);
  })
  .finally(() => {
    console.log("Request finished.");
  });
```

## 3. Throwing an Error Inside .then() (With vs. Without .catch())

Throwing an error inside a `.then()` callback automatically turns the returned Promise into a rejected Promise.

### When There Is a .catch()
Execution immediately skips all remaining `.then()` blocks and jumps straight to the nearest `.catch()` block.

```javascript
Promise.resolve(10)
  .then((num) => {
    if (num < 20) {
      throw new Error("Number is too small.");
    }
    return num * 2;
  })
  .then((result) => {
    console.log("This will be skipped:", result);
  })
  .catch((error) => {
    console.error("Handled:", error.message);
  });
```

### When There Is No .catch()
If an error is thrown inside `.then()` and there is no `.catch()` in the chain, JavaScript triggers an **Unhandled Promise Rejection**. In browsers, this logs an uncaught error in the console. In Node.js, it can crash the entire process.

```javascript
Promise.resolve("start").then(() => {
  throw new Error("Nobody caught this error!");
});
// Result: UnhandledPromiseRejection error
```

## 4. Why .catch() Must Be Placed Towards the End of the Chain

Placing a single `.catch()` at the end of a Promise chain acts as a safety net for every step above it.

* If you place `.catch()` in the middle, it only catches errors from steps before it. Any error thrown in a `.then()` after that `.catch()` will go unhandled.
* A `.catch()` at the end catches both rejected Promises and synchronous runtime errors (such as a `TypeError`) thrown anywhere earlier in the chain.

```javascript
Promise.resolve({ name: "Kiran" })
  .then((user) => {
    return user.address.city; // Throws TypeError because address is undefined
  })
  .then((city) => {
    console.log("City:", city);
  })
  .catch((error) => {
    // Catches errors from any step above
    console.error("Chain failed:", error.message);
  });
```

## 5. How to Do Error Handling and Why It Is the Most Important Part of Promises

Proper error handling in Promises follows three simple habits:

1. Always attach a `.catch()` at the end of every Promise chain.
2. Always reject with an `Error` object (`new Error("message")`) so you get a full stack trace.
3. Log the error clearly and return a safe fallback value if the program needs to continue.

Error handling is the most important part of using Promises because asynchronous operations (like network calls or file reads) fail frequently in real-world applications. Without `.catch()`, failures either go completely unnoticed (silent bugs) or crash the entire application with unhandled rejections.

## References

* [Using promises - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
* [Promise.prototype.then() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)
* [Promise.prototype.catch() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/catch)
* [Promise.prototype.finally() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/finally)
