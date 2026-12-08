# Callbacks and Promise Basics in JavaScript

Before Promises were introduced in JavaScript, developers relied on callbacks to handle asynchronous operations. Understanding the limitations of callbacks explains why Promises exist and how they make asynchronous code easier to manage.

## 1. What Is Callback Hell?

Callback hell (also called the Pyramid of Doom) happens when multiple asynchronous operations depend on each other, causing callbacks to be nested deeply inside other callbacks.

This makes the code:

* Hard to read because it grows horizontally instead of vertically.
* Difficult to debug and maintain.
* Error-prone because each nested level needs its own error handling.

```javascript
getUser(1, (user) => {
  getOrders(user.id, (orders) => {
    getOrderDetails(orders[0], (details) => {
      processPayment(details.total, (receipt) => {
        console.log("Payment complete:", receipt);
      });
    });
  });
});
```

## 2. What Is Inversion of Control in Callbacks?

Inversion of control occurs when you pass your callback function to another function (such as a third-party library or API) and give up control over when and how your code runs.

When you hand over a callback, you are trusting the external function not to:

* Call your callback more than once (for example, charging a customer twice).
* Never call your callback at all.
* Call it with the wrong arguments or swallow errors silently.

```javascript
// You pass your payment callback to an external function
// You no longer control how many times or when chargeCard runs
thirdPartyCheckout(cartItems, function chargeCard() {
  console.log("Customer charged!");
});
```

Promises solve this because the external function returns a Promise object to you and you decide what to do when it settles. A Promise can only settle once.

## 3. What Is a Promise?

A **Promise** is a JavaScript object representing the eventual completion (or failure) of an asynchronous operation and its resulting value.

Instead of passing callbacks into a function, the function returns a Promise immediately and you attach handlers to it.

## 4. Different States of a Promise

A Promise is always in one of three states:

* **Pending:** The initial state. The asynchronous operation has not finished yet.
* **Fulfilled:** The operation completed successfully and the Promise now holds a resulting value.
* **Rejected:** The operation failed and the Promise holds an error or reason for failure.

Once a Promise moves from **pending** to either **fulfilled** or **rejected**, it is considered **settled** and its state can never change again.

## 5. How to Create a New Promise

You create a new Promise using the `new Promise()` constructor. It takes an executor function with two parameters: `resolve` (called on success) and `reject` (called on failure).

```javascript
const checkScore = new Promise((resolve, reject) => {
  const score = 85;

  setTimeout(() => {
    if (score >= 50) {
      resolve("Passed with score: " + score);
    } else {
      reject(new Error("Failed the test."));
    }
  }, 1000);
});
```

## 6. How to Consume an Existing Promise

To use the result of a Promise, attach `.then()` for fulfilled values, `.catch()` for rejected errors and `.finally()` for cleanup code that runs regardless of the outcome.

```javascript
checkScore
  .then((message) => {
    console.log("Success:", message);
  })
  .catch((error) => {
    console.error("Error:", error.message);
  })
  .finally(() => {
    console.log("Score check completed.");
  });
```

## References

* [Promise - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [Using promises - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
* [How to use promises - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Promises)
* [Promise() constructor - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)
