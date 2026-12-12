| [Previous: Run Work Without Blocking the Page](224-run-work-without-blocking-the-page.md) | [Next: Represent Completion with Promises](226-represent-completion-with-promises.md) |
| --- | ---: |

# 225 - Schedule Future Work with Callbacks

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 040 to 048 and 223 to 224.  
**Core idea:** An asynchronous callback runs after an event or operation completes. Pass the function itself so the API can call it later.

## Register a timer callback

~~~js
setTimeout(function () {
    console.log("The timer callback ran");
}, 30);
~~~

The browser stores the callback and invokes it after the timer becomes ready.

## Callback with a result

~~~js
function loadLocalValue(callback) {
    setTimeout(() => {
        callback(null, "Chapter loaded");
    }, 10);
}

loadLocalValue((error, value) => {
    if (error) {
        console.error(error);
        return;
    }
    console.log(value);
});
~~~

Some callback APIs use an error-first convention: the first argument is an error or `null`, followed by the result.

## Events use callbacks too

~~~js
document.querySelector("#save").addEventListener("click", (event) => {
    console.log(`Saved after ${event.type}`);
});
~~~

The listener runs when the click event occurs, not when it is registered.

## Avoid deeply nested callbacks

~~~js
stepOne((first) => {
    stepTwo(first, (second) => {
        stepThree(second, (third) => console.log(third));
    });
});
~~~

Deep nesting can make error handling and order hard to follow. For APIs you control, promises often make chaining clearer. For callback APIs, consider wrapping the callback API in a Promise.

## Solved review

1. **What do you pass to `setTimeout`?** A callback function and a delay.
2. **Why pass `save` instead of `save()` to an event registration?** The event system needs the function to invoke later.
3. **What is the common error-first callback order?** `(error, result)`.

## Solved exercise

Register a callback that prints a value only when no error is supplied:

~~~js
function finish(callback) {
    callback(null, "Complete");
}

finish((error, result) => {
    if (error) return console.error(error);
    console.log(result);
});
~~~

It prints `Complete`.

## Solved coding challenge

Wrap an error-first callback operation in a Promise:

~~~js
function withPromise(operation) {
    return new Promise((resolve, reject) => {
        operation((error, value) => {
            if (error) reject(error);
            else resolve(value);
        });
    });
}

withPromise((callback) => callback(null, 15)).then(console.log);
~~~

The promise fulfills with `15`.

| [Previous: Run Work Without Blocking the Page](224-run-work-without-blocking-the-page.md) | [Next: Represent Completion with Promises](226-represent-completion-with-promises.md) |
| --- | ---: |
## References

- [setTimeout()](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout)
