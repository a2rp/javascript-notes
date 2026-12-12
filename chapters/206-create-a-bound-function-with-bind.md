| [Previous: Set a Function Receiver with apply](205-set-a-function-receiver-with-apply.md) | [Next: Run a Function Expression Immediately](207-run-a-function-expression-immediately.md) |
| --- | ---: |

# 206 - Create a Bound Function with bind

**Course section:** Advanced functions  
**Prerequisites:** Chapters 203 to 205.  
**Core idea:** `bind()` returns a new function with a chosen `this` value and optionally prefilled leading arguments. It does not call the function immediately.

## Keep a method's receiver

~~~js
const player = {
    name: "Ari",
    showName() {
        return this.name;
    },
};

const showPlayerName = player.showName.bind(player);
console.log(showPlayerName());
~~~

The bound function keeps `player` as its receiver, even when stored elsewhere.

## Prefill arguments

~~~js
function formatPrice(currency, amount) {
    return `${currency}${amount.toFixed(2)}`;
}

const formatRupees = formatPrice.bind(null, "â‚¹");
console.log(formatRupees(42));
~~~

The bound argument fills the first parameter; later calls provide the remaining parameters.

## Use bind for a callback

~~~js
const cart = {
    items: ["book", "pen"],
    logItems() {
        console.log(this.items);
    },
};

const logCartItems = cart.logItems.bind(cart);
setTimeout(logCartItems, 0);
~~~

Passing `cart.logItems` alone would lose the receiver. Binding creates a stable callback.

## Solved review

1. **Does `bind` call the function right away?** No, it returns another function.
2. **Can its first arguments be prefilled?** Yes, following the chosen receiver.
3. **Can a later `call` replace a bound receiver?** No, a bound receiver stays fixed for ordinary calls.

## Solved exercise

Create a function that always formats a value as a percentage:

~~~js
function showValue(suffix, value) {
    return `${value}${suffix}`;
}

const showPercent = showValue.bind(null, "%");
console.log(showPercent(75));
~~~

The result is `75%`.

## Solved coding challenge

Make a handler that can be passed to a timer and still updates the intended object:

~~~js
const progress = {
    value: 0,
    advance(step) {
        this.value += step;
        console.log(this.value);
    },
};

const advanceByFive = progress.advance.bind(progress, 5);
advanceByFive();
~~~

The result is `5`.


| [Previous: Set a Function Receiver with apply](205-set-a-function-receiver-with-apply.md) | [Next: Run a Function Expression Immediately](207-run-a-function-expression-immediately.md) |
| --- | ---: |
## References

- [Function.prototype.bind()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
