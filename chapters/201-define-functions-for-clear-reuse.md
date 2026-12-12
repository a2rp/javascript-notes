| [Previous: Choose the Right Function Form](200-choose-the-right-function-form.md) | [Next: Pass Callbacks to Control Work](202-pass-callbacks-to-control-work.md) |
| --- | ---: |

# 201 - Define Functions for Clear Reuse

**Course section:** Advanced functions  
**Prerequisites:** Chapters 040 to 047.  
**Core idea:** Function declarations, expressions, and arrow functions have different syntax and behavior. Parameters define what data a function accepts.

## Function declaration

~~~js
function calculateArea(width, height) {
    return width * height;
}

console.log(calculateArea(4, 6));
~~~

Declarations have names and are available throughout their scope because they are initialized before normal statements run.

## Function expression

~~~js
const calculateDiscount = function (price, rate) {
    return price * rate;
};

console.log(calculateDiscount(80, 0.1));
~~~

An expression creates a function value. The variable must be initialized before it is called.

## Arrow function

~~~js
const addTax = (price, rate) => price + price * rate;
const greet = (name) => `Hello, ${name}`;
const makeRecord = (name) => ({ name, active: true });
~~~

Use braces and `return` for multiple statements. Parentheses around an object literal avoid interpreting its braces as a function body.

~~~js
const describeOrder = (order) => {
    const total = order.quantity * order.unitPrice;
    return `${order.quantity} items cost ${total}`;
};
~~~

## Parameters and arguments

Parameters are names in a definition. Arguments are the values supplied by a call. Defaults apply when an argument is missing or `undefined`:

~~~js
function createGreeting(name = "friend") {
    return `Welcome, ${name}`;
}

console.log(createGreeting());
console.log(createGreeting("Mina"));
~~~

Rest parameters collect remaining arguments into an array:

~~~js
function sumAll(...values) {
    return values.reduce((sum, value) => sum + value, 0);
}
~~~

## Return deliberately

Without `return`, a function returns `undefined`. A return ends that function call immediately:

~~~js
function getLevel(points) {
    if (points < 0) return "invalid";
    if (points >= 100) return "expert";
    return "learner";
}
~~~

## Solved review

1. **What is the difference between a parameter and an argument?** A parameter names an input; an argument is the value passed in a call.
2. **What does an omitted return produce?** `undefined`.
3. **Why wrap an object in parentheses in an arrow expression?** To make it an object value rather than a block body.

## Solved exercise

Create a function with a default unit and return a readable measurement:

~~~js
function measurement(value, unit = "px") {
    return `${value} ${unit}`;
}

console.log(measurement(24));
~~~

The result is `24 px`.

## Solved coding challenge

Write a function that accepts any number of prices and returns their average, or zero when none are given:

~~~js
function averagePrice(...prices) {
    if (prices.length === 0) return 0;
    return prices.reduce((total, price) => total + price, 0) / prices.length;
}

console.log(averagePrice(10, 20, 30));
~~~

The result is `20`.


| [Previous: Choose the Right Function Form](200-choose-the-right-function-form.md) | [Next: Pass Callbacks to Control Work](202-pass-callbacks-to-control-work.md) |
| --- | ---: |
## References

- [Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
