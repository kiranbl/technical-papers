# Promisify and Promise Static Methods in JavaScript

Many older JavaScript APIs use callbacks instead of Promises. Converting callback-based functions into Promises and using built-in Promise static methods allows you to run multiple asynchronous tasks cleanly and concurrently.

## 1. How to Promisify a Callback-Based Function

Promisification is the process of wrapping an asynchronous callback-based function inside a `new Promise()` constructor so it returns a Promise instead of taking a callback.

* Call `resolve(result)` when the operation succeeds.
* Call `reject(error)` when the operation fails.

### Example: Promisifying setTimeout

```javascript
function wait(milliseconds) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`Waited for ${milliseconds}ms`);
    }, milliseconds);
  });
}

wait(1000).then((message) => {
  console.log(message); // Waited for 1000ms
});
```

## 2. Promise.resolve() and Promise.reject()

These helper methods create a Promise that is already settled. They are useful for testing, returning cached values, or standardizing return types.

* **`Promise.resolve(value)`:** Returns a Promise that is immediately fulfilled with the given value.
* **`Promise.reject(reason)`:** Returns a Promise that is immediately rejected with the given error.

```javascript
Promise.resolve("Cached user data").then((data) => {
  console.log(data); // Cached user data
});

Promise.reject(new Error("Invalid token")).catch((error) => {
  console.error(error.message); // Invalid token
});
```

## 3. Consuming Multiple Promises with Promise.all()

`Promise.all()` takes an array of Promises and runs them concurrently.

* If all Promises fulfill, it returns an array of results in the exact same order as the input array.
* It is fail-fast: if even one Promise rejects, `Promise.all()` immediately rejects with that error.

```javascript
const fetchUser = Promise.resolve({ id: 1, name: "Kiran" });
const fetchScore = Promise.resolve(95);
const fetchRole = Promise.resolve("Developer");

Promise.all([fetchUser, fetchScore, fetchRole])
  .then(([user, score, role]) => {
    console.log(user.name, score, role); // Kiran 95 Developer
  })
  .catch((error) => {
    console.error("One of the promises failed:", error.message);
  });
```

## 4. Other Promise Static Methods

JavaScript provides three additional methods for handling multiple Promises depending on how you want to handle failures and speed:

* **`Promise.allSettled()`:** Waits for every Promise to finish (whether fulfilled or rejected) and returns an array of objects describing each outcome (`status`, `value`, or `reason`). It never rejects.
* **`Promise.any()`:** Resolves as soon as the first Promise fulfills. It ignores rejections unless all Promises reject, in which case it rejects with an `AggregateError`.
* **`Promise.race()`:** Settles as soon as the very first Promise settles, whether that first Promise fulfills or rejects.

```javascript
const fastFail = new Promise((_, reject) =>
  setTimeout(() => reject(new Error("Fast error")), 100)
);
const mediumSuccess = new Promise((resolve) =>
  setTimeout(() => resolve("Medium success"), 200)
);
const slowSuccess = new Promise((resolve) =>
  setTimeout(() => resolve("Slow success"), 400)
);

// Promise.allSettled: waits for all and reports each result
Promise.allSettled([fastFail, mediumSuccess]).then((results) => {
  console.log("allSettled:", results);
});

// Promise.any: returns the first fulfilled value ("Medium success")
Promise.any([fastFail, mediumSuccess, slowSuccess]).then((value) => {
  console.log("any:", value);
});

// Promise.race: settles with the fastest promise (rejects with "Fast error")
Promise.race([fastFail, mediumSuccess])
  .then((value) => console.log("race:", value))
  .catch((error) => console.error("race failed:", error.message));
```

## References

* [Promise - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [Using promises - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
* [Promise.resolve() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve)
* [Promise.reject() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/reject)
* [Promise.all() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
* [Promise.allSettled() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
* [Promise.any() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/any)
* [Promise.race() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race)
