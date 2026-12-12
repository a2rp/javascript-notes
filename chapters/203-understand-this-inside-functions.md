| [Previous: Pass Callbacks to Control Work](202-pass-callbacks-to-control-work.md) | [Next: Set a Function Receiver with call](204-set-a-function-receiver-with-call.md) |
| --- | ---: |

# 203 - Understand this Inside Functions

**Course section:** Advanced functions  
**Prerequisites:** Chapters 049 to 055 and 200 to 202.  
**Core idea:** In a regular function, `this` depends on how the function is called. An arrow function inherits `this` from its surrounding scope.

## A method call supplies its receiver

~~~js
const account = {
    owner: "Ravi",
    describe() {
        return `Account owner: ${this.owner}`;
    },
};

console.log(account.describe());
~~~

Because the call is `account.describe()`, `this` refers to `account` for that call.

## Extracting a method changes the call

~~~js
const describeAccount = account.describe;
// describeAccount() no longer has account as its receiver.
~~~

In strict mode a plain regular-function call has `this` set to `undefined`. Do not rely on a browser global object as an accidental fallback.

## Arrow functions inherit this

~~~js
const timer = {
    seconds: 0,
    start() {
        setTimeout(() => {
            this.seconds += 1;
            console.log(this.seconds);
        }, 100);
    },
};

timer.start();
~~~

The arrow callback uses the `this` from `start`, which is `timer`. An arrow method on an object does not create a receiver-bound method:

~~~js
const counter = {
    value: 2,
    read: () => this.value,
};
~~~

Here `read` inherits an outer `this`, so it does not reliably refer to `counter`. Prefer method syntax when a method needs its object.

## Event listener note

A regular function used as an event listener generally receives the element as `this`. An arrow listener keeps its surrounding `this`. Prefer `event.currentTarget` when you want the element explicitly:

~~~js
button.addEventListener("click", function (event) {
    console.log(event.currentTarget);
});
~~~

## Solved review

1. **What determines `this` for a regular function?** Its call form, not where the function was written.
2. **What does an arrow function do with `this`?** It captures the surrounding value and has no own `this`.
3. **Why might an extracted method fail?** Its call no longer supplies the original object as receiver.

## Solved exercise

Fix a method so it uses the object's own `this`:

~~~js
const profile = {
    name: "Ira",
    getName() {
        return this.name;
    },
};

console.log(profile.getName());
~~~

The result is `Ira`.

## Solved coding challenge

Create a delayed notifier that reads the current object's message:

~~~js
const notifier = {
    message: "Build complete",
    sendLater() {
        setTimeout(() => console.log(this.message), 50);
    },
};

notifier.sendLater();
~~~

The arrow callback retains the method call's receiver and prints `Build complete`.


| [Previous: Pass Callbacks to Control Work](202-pass-callbacks-to-control-work.md) | [Next: Set a Function Receiver with call](204-set-a-function-receiver-with-call.md) |
| --- | ---: |
## References

- [this operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
