| [Previous: Define Functions for Clear Reuse](201-define-functions-for-clear-reuse.md) | [Next: Understand this Inside Functions](203-understand-this-inside-functions.md) |
| --- | ---: |

# 202 - Pass Callbacks to Control Work

**Course section:** Advanced functions  
**Prerequisites:** Chapters 040 to 047.  
**Core idea:** A callback is a function passed to another function so it can run at a useful time or customize behavior.

## Pass the function, not its result

~~~js
function showSaved() {
    console.log("Saved");
}

function finishTask(callback) {
    console.log("Working");
    callback();
}

finishTask(showSaved);
~~~

Passing `showSaved` lets `finishTask` invoke it. Passing `showSaved()` would invoke it immediately and pass its return value.

## Callback with data

~~~js
function mapValue(value, callback) {
    return callback(value);
}

const label = mapValue(12, (score) => `Score: ${score}`);
console.log(label);
~~~

The receiving function chooses when and what to send to the callback.

## Built-in array callbacks

~~~js
const prices = [8, 14, 21];
const withTax = prices.map((price) => price * 1.08);
const expensive = prices.filter((price) => price >= 14);
const total = prices.reduce((sum, price) => sum + price, 0);
~~~

`map` transforms each item, `filter` keeps matching items, and `reduce` combines items into one result.

## Asynchronous callbacks

~~~js
setTimeout(() => {
    console.log("This runs after the delay");
}, 300);
~~~

The browser schedules the callback. The rest of the current script can continue before it runs. Event listeners also receive callbacks:

~~~js
button.addEventListener("click", () => {
    console.log("The button was clicked");
});
~~~

## Keep callbacks understandable

- Use a named function when the logic is reused or deserves a name.
- Use a short inline arrow for small one-off behavior.
- Avoid deeply nested callbacks when promises or `async` functions make the flow clearer.
- Check which arguments an API supplies to its callback.

## Solved review

1. **What is a callback?** A function supplied to another function for later invocation.
2. **What is the difference between `items.map(format)` and `items.map(format())`?** The first passes a function; the second calls `format` immediately.
3. **Does a timeout callback run before the current synchronous code finishes?** No. It is scheduled for a later turn.

## Solved exercise

Use a callback to turn a temperature in Celsius into a rounded Fahrenheit value:

~~~js
function convertTemperature(celsius, converter) {
    return converter(celsius);
}

const fahrenheit = convertTemperature(20, (value) => Math.round(value * 9 / 5 + 32));
console.log(fahrenheit);
~~~

The result is `68`.

## Solved coding challenge

Create a function that calls one callback for success and another for an invalid value:

~~~js
function checkQuantity(quantity, onValid, onInvalid) {
    if (Number.isInteger(quantity) && quantity > 0) {
        onValid(quantity);
    } else {
        onInvalid(quantity);
    }
}

checkQuantity(3, (value) => console.log(`Accepted ${value}`), () => console.log("Try a positive whole number"));
~~~

The valid callback receives `3` and prints `Accepted 3`.


| [Previous: Define Functions for Clear Reuse](201-define-functions-for-clear-reuse.md) | [Next: Understand this Inside Functions](203-understand-this-inside-functions.md) |
| --- | ---: |
## References

- [Callback function](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)
