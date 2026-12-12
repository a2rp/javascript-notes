| [Previous: Understand this Inside Functions](203-understand-this-inside-functions.md) | [Next: Set a Function Receiver with apply](205-set-a-function-receiver-with-apply.md) |
| --- | ---: |

# 204 - Set a Function Receiver with call

**Course section:** Advanced functions  
**Prerequisites:** Chapters 203 and 049 to 055.  
**Core idea:** `call()` invokes a regular function immediately with a chosen `this` value and separately supplied arguments.

## Borrow a method

~~~js
function describeRole(role, team) {
    return `${this.name} works as ${role} on ${team}`;
}

const developer = { name: "Ash" };
const result = describeRole.call(developer, "developer", "Web");
console.log(result);
~~~

The first argument becomes `this`. The remaining arguments are passed to the function in order.

## Reuse an existing method

~~~js
const first = { name: "Mira" };
const second = { name: "Dev" };

function introduce() {
    return `I am ${this.name}`;
}

console.log(introduce.call(first));
console.log(introduce.call(second));
~~~

One function can work with different data objects without duplicating its logic.

## call versus a normal method call

~~~js
const total = Math.max.call(null, 4, 10, 7);
~~~

This example needs no receiver, but `Math.max(4, 10, 7)` is clearer. Use `call` when selecting a meaningful receiver or borrowing a function.

For a non-strict regular function, JavaScript may substitute a global receiver for `null` or `undefined`. Strict functions preserve the supplied `null` or `undefined`. Primitive receivers can also be boxed in non-strict code. Avoid depending on these conversions.

## Solved review

1. **What is the first argument to `call`?** The value used as `this`.
2. **How are later arguments supplied?** Individually and in parameter order.
3. **Does `call` return the function's result?** Yes.

## Solved exercise

Call a greeting function with a profile as its receiver:

~~~js
function greet() {
    return `Hello, ${this.name}`;
}

console.log(greet.call({ name: "Nia" }));
~~~

The result is `Hello, Nia`.

## Solved coding challenge

Use one method to calculate shipping for two orders:

~~~js
function shippingCost(rate) {
    return this.weight * rate;
}

const lightOrder = { weight: 2 };
const heavyOrder = { weight: 5 };

console.log(shippingCost.call(lightOrder, 4));
console.log(shippingCost.call(heavyOrder, 4));
~~~

The results are `8` and `20`.


| [Previous: Understand this Inside Functions](203-understand-this-inside-functions.md) | [Next: Set a Function Receiver with apply](205-set-a-function-receiver-with-apply.md) |
| --- | ---: |
## References

- [Function.prototype.call()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
