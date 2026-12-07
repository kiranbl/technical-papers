# Loops and Iteration in JavaScript

Loops allow you to execute a block of code repeatedly. Choosing the right loop or array method makes your code cleaner, easier to read and less prone to off-by-one errors.

## 1. Different Types of Loops

JavaScript provides several ways to loop through numbers, arrays and objects.

### Numeric for Loop
Use a standard `for` loop when you know the exact number of iterations or need direct access to the index.

```javascript
for (let index = 0; index < 3; index++) {
  console.log("Step:", index);
}
// Output: Step: 0, Step: 1, Step: 2
```

### while Loop
Use a `while` loop when the number of iterations is not known in advance and depends on a condition staying true.

```javascript
let count = 3;

while (count > 0) {
  console.log("Countdown:", count);
  count--;
}
// Output: Countdown: 3, Countdown: 2, Countdown: 1
```

### for...of Loop
Use `for...of` to iterate directly over the values of iterable objects such as arrays and strings. You can use `break` and `continue` inside it.

```javascript
const fruits = ["apple", "banana", "mango"];

for (const fruit of fruits) {
  console.log(fruit);
}
// Output: apple, banana, mango
```

### for...in Loop
Use `for...in` to iterate over the enumerable property keys of an object. Avoid using it on arrays because it iterates over keys as strings and can include inherited properties.

```javascript
const player = { name: "Kiran", runs: 45, team: "Blue" };

for (const key in player) {
  console.log(key + ":", player[key]);
}
// Output: name: Kiran, runs: 45, team: Blue
```

### Array.prototype.forEach
Use `forEach` to run a callback function once for each element in an array. Unlike `for` or `for...of`, you cannot stop a `forEach` loop early with `break`.

```javascript
const scores = [10, 20, 30];

scores.forEach((score, index) => {
  console.log(index, score);
});
// Output: 0 10, 1 20, 2 30
```

## 2. When to Use forEach vs. map, filter and reduce

Choosing between `forEach` and other array utility methods depends on whether you need a new value returned.

* **Use `forEach`:** When you only want to perform side effects, such as logging values, updating the DOM, or saving records. It always returns `undefined`.
* **Use `map`:** When you want to transform every item in an array and get a new array of the same length.
* **Use `filter`:** When you want a new array containing only the items that match a condition.
* **Use `reduce`:** When you want to combine all items in an array into a single result, such as a sum, average, or summary object.

```javascript
const prices = [100, 250, 400];

// forEach: side effect only (returns undefined)
prices.forEach((price) => console.log("Price:", price));

// map: transform into a new array
const withTax = prices.map((price) => price * 1.1);
console.log(withTax); // [110, 275, 440]

// filter: keep items matching a condition
const expensive = prices.filter((price) => price > 200);
console.log(expensive); // [250, 400]

// reduce: combine into a single value
const total = prices.reduce((sum, price) => sum + price, 0);
console.log(total); // 750
```

## References

* [Loops and iteration - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
* [for...of - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of)
* [for...in - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in)
* [Array.prototype.forEach() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
* [Array.prototype.map() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
* [Array.prototype.filter() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
* [Array.prototype.reduce() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
