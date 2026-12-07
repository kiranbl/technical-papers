# JavaScript Array Utility Methods

JavaScript arrays include built-in methods for adding, removing, searching and transforming data. Knowing whether a method mutates the original array helps prevent unexpected side effects.

## 1. Mutable vs. Immutable Methods

* **Mutable methods:** Modify the original array directly in memory.
* **Immutable methods:** Leave the original array unchanged and return a new array or value.

```javascript
// Mutable example
const listA = [1, 2, 3];
listA.push(4);
console.log(listA); // [1, 2, 3, 4] (original changed)

// Immutable example
const listB = [1, 2, 3];
const listC = listB.concat(4);
console.log(listB); // [1, 2, 3] (original unchanged)
console.log(listC); // [1, 2, 3, 4]
```

## 2. Basic Array Methods

* **`push()` (Mutable):** Adds one or more elements to the end of an array and returns the new length.
* **`pop()` (Mutable):** Removes the last element from an array and returns that element.
* **`concat()` (Immutable):** Merges two or more arrays and returns a new array.
* **`slice(start, end)` (Immutable):** Returns a shallow copy of a portion of an array without modifying the original.
* **`splice(start, deleteCount, ...items)` (Mutable):** Adds, removes, or replaces elements in place.
* **`join(separator)` (Immutable):** Combines all array elements into a single string.
* **`flat(depth)` (Immutable):** Creates a new array with nested sub-arrays flattened to the specified depth.

```javascript
const fruits = ["apple", "banana"];
fruits.push("mango");         // Mutable: ["apple", "banana", "mango"]
const last = fruits.pop();    // Mutable: last = "mango", fruits = ["apple", "banana"]

const moreFruits = fruits.concat(["orange"]); // Immutable: ["apple", "banana", "orange"]
const part = moreFruits.slice(0, 2);          // Immutable: ["apple", "banana"]

moreFruits.splice(1, 1, "grape"); // Mutable: replaces "banana" -> ["apple", "grape", "orange"]

const text = moreFruits.join(", "); // Immutable: "apple, grape, orange"
const nested = [1, [2, [3]]];
const flatArr = nested.flat(2);     // Immutable: [1, 2, 3]
```

## 3. Finding Methods

All finding methods are **Immutable** because they only inspect the array without changing it.

* **`find()` (Immutable):** Returns the first element that satisfies the callback condition, or `undefined`.
* **`findIndex()` (Immutable):** Returns the index of the first matching element, or `-1`.
* **`indexOf()` (Immutable):** Returns the first index where a given value is found, or `-1`.
* **`includes()` (Immutable):** Returns `true` if the array contains a specific value, otherwise `false`.

```javascript
const scores = [15, 40, 65, 90];

const high = scores.find((score) => score > 50);           // 65
const highIndex = scores.findIndex((score) => score > 50); // 2
const pos = scores.indexOf(40);                            // 1
const hasNinety = scores.includes(90);                     // true
```

## 4. Higher-Order Functions

* **`forEach()` (Immutable by itself):** Runs a function for each element for side effects and returns `undefined`.
* **`filter()` (Immutable):** Returns a new array with elements that pass a test.
* **`map()` (Immutable):** Returns a new array by transforming every element.
* **`reduce()` (Immutable):** Reduces the array to a single accumulated value.
* **`sort()` (Mutable):** Sorts the elements of an array in place. Always pass a compare function when sorting numbers.

```javascript
const numbers = [30, 5, 20, 10];

numbers.forEach((num) => console.log(num)); // Logs each number

const aboveTen = numbers.filter((num) => num > 10); // [30, 20]
const doubled = numbers.map((num) => num * 2);      // [60, 10, 40, 20]
const total = numbers.reduce((sum, num) => sum + num, 0); // 65

// Mutable: sorts numbers in ascending order
numbers.sort((a, b) => a - b);
console.log(numbers); // [5, 10, 20, 30]
```

## 5. Array Method Chaining

Because methods like `filter`, `map` and `reduce` return new arrays (or values), you can chain them together into a single readable pipeline without creating temporary variables.

```javascript
const orders = [
  { item: "Book", price: 20, delivered: true },
  { item: "Pen", price: 5, delivered: false },
  { item: "Bag", price: 50, delivered: true },
];

const deliveredTotal = orders
  .filter((order) => order.delivered)
  .map((order) => order.price)
  .reduce((sum, price) => sum + price, 0);

console.log(deliveredTotal); // 70
```

## References

* [Array - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
* [Array.prototype.splice() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
* [Array.prototype.slice() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
* [Array.prototype.find() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
* [Array.prototype.sort() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
* [Array.prototype.reduce() - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
