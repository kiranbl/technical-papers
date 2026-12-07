# JavaScript Clean Code and LMS Best Practices

Writing code that works is only the first step. Following consistent formatting and naming standards makes your code easier to read, debug and review.

## 1. Consistent Indentation and Formatting

Use consistent indentation (2 spaces is standard in JavaScript) to clearly show code blocks and nesting. Add spaces around operators and after commas to improve readability.

```javascript
// Bad: inconsistent indentation and cramped spacing
function calculateScore(runs,balls){
if(balls===0){
return 0;
}
  return (runs/balls)*100;
}

// Good: consistent 2-space indentation and clear spacing
function calculateScore(runs, balls) {
  if (balls === 0) {
    return 0;
  }
  return (runs / balls) * 100;
}
```

## 2. Meaningful Variable and Function Naming

Choose names that explain what a variable stores or what a function does.

* **Use camelCase:** Standard convention for variables and functions (for example, `totalRuns`, `getTopPlayers`).
* **Use nouns for variables:** Describe the data clearly instead of using vague names like `x`, `temp`, or `data`.
* **Use verb phrases for functions:** Start with an action word like `calculate`, `get`, `filter`, or `validate`.
* **Use boolean prefixes:** Start boolean variables with `is`, `has`, or `can` (for example, `isValid`, `hasPassed`).

```javascript
// Bad: unclear names
const d = 10;
const flag = true;
function calc(a, b) {
  return a * b;
}

// Good: descriptive names
const discountPercent = 10;
const isDelivered = true;
function calculateTotalPrice(unitPrice, quantity) {
  return unitPrice * quantity;
}
```

## 3. Loop Variable Naming

Avoid unclear single-letter loop variables like `a`, `b`, or `x`. Use `index` for numeric `for` loops and use singular nouns when iterating over arrays with `for...of` or higher-order functions.

```javascript
const players = ["Virat", "Rohit", "Gill"];

// Bad: single-letter parameter name
players.forEach((p) => {
  console.log(p);
});

// Good: descriptive singular noun
for (const player of players) {
  console.log(player);
}

// Good: clear index name in numeric loops
for (let index = 0; index < players.length; index++) {
  console.log(index, players[index]);
}
```

## 4. Other Essential Best Practices

* **Default to `const`:** Use `const` for variables that are not reassigned, `let` when reassignment is required and never use `var`.
* **Always use strict equality:** Use `===` and `!==` instead of `==` and `!=` to avoid unexpected type coercion.
* **Keep functions small and focused:** Each function should do one clear job. If a function grows too long, split it into smaller helper functions.
* **Avoid magic numbers:** Store unexplained numbers in named constants so their purpose is obvious.
* **Clean up before committing:** Remove unused variables, commented-out dead code and temporary `console.log()` statements before pushing to GitLab.

```javascript
// Bad: magic number and loose equality
function isEligible(age) {
  if (age == 18 || age > 18) {
    return true;
  }
  return false;
}

// Good: named constant, strict comparison and clean return
const MINIMUM_AGE = 18;

function isEligible(age) {
  return age >= MINIMUM_AGE;
}
```

## References

* [MDN Web Docs - JavaScript Guidelines](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide/JavaScript)
* [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
