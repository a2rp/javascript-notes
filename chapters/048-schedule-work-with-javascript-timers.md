| [Previous: Write JavaScript Arrow Functions](047-write-javascript-arrow-functions.md) | [Next: Model Data with JavaScript Objects](049-model-data-with-javascript-objects.md) |
| --- | ---: |

# 048 - Schedule Work with JavaScript Timers

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 047. You should know function expressions, callbacks, and arrow functions.  
**Core idea:** Timer functions schedule callbacks to run after a delay or repeatedly, without pausing the rest of the program.

## Run a callback later with setTimeout

setTimeout schedules one callback after a delay measured in milliseconds:

~~~js
setTimeout(() => {
    console.log("This runs later");
}, 1000);

console.log("This runs first");
~~~

The second argument is a delay in milliseconds. A value of 1000 is about one second.

## Pass a function, not its result

Pass the function itself so the timer can call it later:

~~~js
function showReminder() {
    console.log("Take a short break");
}

setTimeout(showReminder, 1500);
~~~

Adding parentheses calls the function immediately and passes its return value:

~~~js
// Correct: schedule the function to run later.
setTimeout(showReminder, 1500);

// Incorrect for scheduling: runs showReminder now.
// setTimeout(showReminder(), 1500);
~~~

## Use a callback with arguments

You can pass values after the delay. The timer passes them to the callback:

~~~js
function announce(topic, level) {
    console.log(topic + " - " + level);
}

setTimeout(announce, 500, "Functions", "Beginner");
~~~

An arrow function is another way to close over values:

~~~js
const topic = "Objects";

setTimeout(() => {
    console.log("Next topic: " + topic);
}, 500);
~~~

## Timers do not pause the program

JavaScript schedules the callback and continues running other code:

~~~js
console.log("Start");

setTimeout(() => {
    console.log("Timer callback");
}, 0);

console.log("End");
~~~

The order is Start, End, then Timer callback. Even a zero delay waits until the current synchronous work finishes.

## A delay is not an exact start time

The requested delay is the earliest time a callback can run. The callback may run later if JavaScript is busy or the environment is waiting to process other work.

Timers do not interrupt a long-running function. Keep callbacks short so the page remains responsive.

## Cancel a timeout

setTimeout returns an identifier. Pass that identifier to clearTimeout before the callback runs to cancel it:

~~~js
const timeoutId = setTimeout(() => {
    console.log("This will not appear");
}, 5000);

clearTimeout(timeoutId);
~~~

In an interactive browser, you might keep the identifier so a user can cancel a pending action.

~~~js
let reminderId;

function scheduleReminder() {
    clearTimeout(reminderId);
    reminderId = setTimeout(() => {
        console.log("Reminder");
    }, 3000);
}

function cancelReminder() {
    clearTimeout(reminderId);
    reminderId = undefined;
}
~~~

Clearing a timer that has already completed does not run the callback again.

## Repeat work with setInterval

setInterval schedules a callback repeatedly with a delay between runs:

~~~js
let seconds = 0;

const intervalId = setInterval(() => {
    seconds += 1;
    console.log(seconds);
}, 1000);
~~~

This code continues until the interval is cleared. Use clearInterval to stop it:

~~~js
clearInterval(intervalId);
~~~

In a real app, call clearInterval at the right condition or when the feature is no longer needed.

## Build a short countdown

~~~js
let count = 3;

const countdownId = setInterval(() => {
    console.log(count);
    count -= 1;

    if (count < 0) {
        clearInterval(countdownId);
        console.log("Finished");
    }
}, 1000);
~~~

The first callback runs after the interval delay. For a countdown that displays the starting value immediately, print it before scheduling the first tick.

## Use repeated setTimeout for sequential work

With setInterval, callbacks are scheduled on a repeating cadence. A repeated setTimeout schedules the next wait after the current callback completes:

~~~js
let attempt = 0;

function checkAgain() {
    attempt += 1;
    console.log("Check", attempt);

    if (attempt < 3) {
        setTimeout(checkAgain, 1000);
    }
}

setTimeout(checkAgain, 1000);
~~~

This pattern is useful when each step should finish before the next delay begins.

## Avoid string timer code

Do not pass JavaScript source as a string:

~~~js
// Avoid:
// setTimeout("showReminder()", 1000);

// Prefer:
setTimeout(showReminder, 1000);
~~~

Passing a function is easier to read, safer, and easier to debug.

## Common mistakes

- Calling the callback immediately by writing callback() in the timer call.
- Thinking a timer pauses JavaScript.
- Expecting a delay to be an exact execution time.
- Forgetting to clear an interval, so it runs indefinitely.
- Using setInterval when each operation must finish before the next one is scheduled.
- Passing code as a string instead of passing a function.

## Exercises with solutions

### Exercise 1 - Schedule a message

Schedule a message to run after 800 milliseconds.

~~~js
setTimeout(() => {
    console.log("Scheduled message");
}, 800);
~~~

### Exercise 2 - Cancel a timeout

Create a timeout and cancel it before it runs.

~~~js
const taskId = setTimeout(() => {
    console.log("Canceled task");
}, 2000);

clearTimeout(taskId);
~~~

### Exercise 3 - Stop a repeating timer

Print a counter every half second, then stop after three ticks.

~~~js
let ticks = 0;

const timerId = setInterval(() => {
    ticks += 1;
    console.log(ticks);

    if (ticks === 3) {
        clearInterval(timerId);
    }
}, 500);
~~~

## Coding challenges with solutions

### Challenge 1 - Start a cancellable notice

Create start and stop functions for a delayed notice.

~~~js
let noticeId;

function startNotice() {
    clearTimeout(noticeId);
    noticeId = setTimeout(() => {
        console.log("Your session is ready");
    }, 2500);
}

function stopNotice() {
    clearTimeout(noticeId);
    noticeId = undefined;
}

startNotice();
// Call stopNotice() before 2.5 seconds to cancel the notice.
~~~

### Challenge 2 - Count down from five

Show 5 through 1, then print "Go" and stop.

~~~js
let countdown = 5;

const countdownTimer = setInterval(() => {
    console.log(countdown);
    countdown -= 1;

    if (countdown === 0) {
        clearInterval(countdownTimer);
        console.log("Go");
    }
}, 1000);
~~~

### Challenge 3 - Run sequential checks

Schedule a check, then schedule the next check only after the previous callback finishes.

~~~js
let checks = 0;

function runCheck() {
    checks += 1;
    console.log("Check complete:", checks);

    if (checks < 3) {
        setTimeout(runCheck, 700);
    }
}

setTimeout(runCheck, 700);
~~~

## Review

- setTimeout schedules one callback, and clearTimeout cancels it.
- setInterval repeats a callback, and clearInterval stops it.
- Timer delays are minimum waits, not exact execution guarantees.
- JavaScript continues running while a timer is waiting.
- Pass a function reference or callback, not a string of code.

| [Previous: Write JavaScript Arrow Functions](047-write-javascript-arrow-functions.md) | [Next: Model Data with JavaScript Objects](049-model-data-with-javascript-objects.md) |
| --- | ---: |
## References

- [Window.setTimeout()](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout)
