# CSS Layout Basics: Box Model, Display Types and Positioning

## Overview

Web browsers treat every HTML element as a rectangular box. To build clean web pages, developers need to understand how boxes are sized, how elements line up on a page, and how elements move using CSS positioning. This paper explains three basic CSS layout topics with simple examples: the CSS Box Model, Inline versus Block elements, and the five types of CSS positioning.

## 1. The CSS Box Model

Every HTML element has four layers wrapped around it from the inside out:

1. **Content:** The text, image, or items inside the element.
2. **Padding:** The empty space between the content and the border.
3. **Border:** The line around the padding and content.
4. **Margin:** The outer space that pushes other elements away.

By default, CSS uses `box-sizing: content-box`. This adds padding and border widths on top of your set `width`, making the box bigger. Using `box-sizing: border-box` keeps padding and border inside your set `width` so the total size stays fixed.

### Box Model Example

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <title>Box Model Example</title>
        <style>
            .box,
            .box1 {
                box-sizing: border-box;
                width: 250px;
                height: 200px;
                padding: 20px;
                border: 4px solid blue;
                margin: 20px;
                background-color: lightblue;
            }

            .box1 {
                //box-sizing: content-box;
                //margin: 30px;
                background-color: red;
            }
        </style>
    </head>
    <body>
        <div class="box">This box stays 250px wide.</div>

        <div class="box1">This box stays 250px wide.</div>
    </body>
</html>

```

## 2. Inline vs. Block Elements

HTML elements follow two main display rules on a page:

* **Block Elements:** Always start on a new line and take up the full width of the screen or parent container. You can set `width`, `height`, `margin`, and `padding` on all four sides. Common examples are `<div>`, `<p>`, and `<h1>`.
* **Inline Elements:** Stay on the same line next to other text or items. They only take up as much width as their content needs, and they ignore `width`, `height`, and top or bottom `margin`. Common examples are `<span>`, `<a>`, and `<strong>`.
* **Inline-Block Elements:** Stay side-by-side on the same line like inline elements, but allow custom `width`, `height`, and vertical margins like block elements.

### Inline vs. Block Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Inline vs Block Example</title>
  <style>
    .block-item {
      display: block;
      width: 300px;
      padding: 10px;
      margin-bottom: 10px;
      background-color: yellow;
    }

    .inline-item {
      display: inline;
      padding: 5px;
      background-color: lightgreen;
    }
  </style>
</head>
<body>
  <div class="block-item">Block Element 1</div>
  <div class="block-item">Block Element 2</div>

  <span class="inline-item">Inline 1</span>
  <span class="inline-item">Inline 2</span>
</body>
</html>
```

## 3. CSS Positioning Types

The CSS `position` property controls how an element is placed on the page and how `top`, `right`, `bottom`, and `left` move it. CSS has five positioning types:

* **Static Positioning (`position: static`):** The default position for every HTML element. Elements follow the normal page flow, and `top`, `right`, `bottom`, and `left` have no effect.
* **Relative Positioning (`position: relative`):** Keeps the element in its normal spot in the page flow and reserves its empty space. Adding `top` or `left` shifts the element from its original position, and it serves as an anchor for `absolute` child elements.
* **Absolute Positioning (`position: absolute`):** Removes the element from the normal page flow so other items ignore its space. It moves relative to its nearest positioned parent (such as a parent with `position: relative`), or the browser window if no positioned parent exists.
* **Fixed Positioning (`position: fixed`):** Removes the element from the normal page flow and locks it to the browser window. It stays in the exact same spot on the screen even when the user scrolls.
* **Sticky Positioning (`position: sticky`):** Behaves like `relative` until the user scrolls past a set offset such as `top: 0`, and then sticks in place inside its parent container.

### Positioning Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>All 5 Positioning Types</title>
  <style>
    body {
      height: 1500px;
      font-family: Arial, sans-serif;
    }

    .static-box {
      position: static;
      padding: 10px;
      background-color: lightgray;
      margin-bottom: 10px;
    }

    .sticky-bar {
      position: sticky;
      top: 0;
      padding: 10px;
      background-color: yellow;
      border: 1px solid orange;
    }

    .relative-card {
      position: relative;
      width: 250px;
      padding: 20px;
      margin-top: 20px;
      border: 2px solid black;
    }

    .absolute-badge {
      position: absolute;
      top: 10px;
      right: 10px;
      padding: 4px 8px;
      background-color: red;
      color: white;
    }

    .fixed-button {
      position: fixed;
      bottom: 20px;
      right: 20px;
      padding: 10px 14px;
      background-color: blue;
      color: white;
    }
  </style>
</head>
<body>
  <div class="static-box">1. Static: Default page flow.</div>
  <div class="sticky-bar">5. Sticky: Scroll down to see me stick at the top.</div>

  <div class="relative-card">
    <span class="absolute-badge">3. Absolute</span>
    <h3>2. Relative Card</h3>
    <p>The badge is anchored to the top-right corner of this card.</p>
  </div>

  <div class="fixed-button">4. Fixed Button</div>
</body>
</html>
```

## References

* [MDN Web Docs: The Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Introduction_to_the_CSS_box_model)
* [MDN Web Docs: CSS display](https://developer.mozilla.org/en-US/docs/Web/CSS/display)
* [MDN Web Docs: CSS position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
* [web.dev: Learn CSS Box Model](https://web.dev/learn/css/box-model)
