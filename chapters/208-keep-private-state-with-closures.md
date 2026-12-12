| [Previous: Run a Function Expression Immediately](207-run-a-function-expression-immediately.md) | [Next: Use Function References Effectively](209-use-function-references-effectively.md) |
| --- | ---: |

# 208 - Keep Private State with Closures

**Course section:** Advanced functions  
**Prerequisites:** Chapters 040 to 047 and 056.  
**Core idea:** A closure is a function together with access to variables from the scope where that function was created.

## A function remembers its outer value

~~~js
function makeGreeting(greeting) {
    return function (name) {
        return `${greeting}, ${name}`;
    };
}

const welcome = makeGreeting("Welcome");
console.log(welcome("Noor"));
~~~

Even after `makeGreeting` finishes, the returned function can still read `greeting`.

## Keep state private

~~~js
function createCounter() {
    let count = 0;

    return {
        increment() {
            count += 1;
            return count;
        },
        read() {
            return count;
        },
    };
}

const counter = createCounter();
console.log(counter.increment());
console.log(counter.read());
~~~

The `count` variable cannot be accessed directly from outside. The returned methods share access to the same binding.

## Closures inside loops

Use `let` when each loop iteration needs its own binding:

~~~js
const readers = [];
for (let index = 0; index < 3; index += 1) {
    readers.push(() => index);
}

console.log(readers.map((read) => read()));
~~~

The output is `[0, 1, 2]`. With `var`, callbacks would share one function-scoped variable.

## Solved review

1. **What does a closure retain access to?** Variables in the lexical environment where its function was created.
2. **Does the outer function need to remain running?** No.
3. **Why can closures help encapsulate state?** They expose chosen operations while keeping the captured variable out of direct reach.

## Solved exercise

Create a private multiplier that remembers a factor:

~~~js
function makeMultiplier(factor) {
    return (value) => value * factor;
}

const triple = makeMultiplier(3);
console.log(triple(7));
~~~

The result is `21`.

## Solved coding challenge

Make an inventory item with a private quantity and safe update operations:

~~~js
function createInventoryItem(initialQuantity) {
    let quantity = initialQuantity;
    return {
        add(amount) {
            if (amount > 0) quantity += amount;
            return quantity;
        },
        getQuantity() {
            return quantity;
        },
    };
}

const item = createInventoryItem(4);
item.add(3);
console.log(item.getQuantity());
~~~

The result is `7`, and the private variable cannot be set directly.


| [Previous: Run a Function Expression Immediately](207-run-a-function-expression-immediately.md) | [Next: Use Function References Effectively](209-use-function-references-effectively.md) |
| --- | ---: |
## References

- [Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures)
