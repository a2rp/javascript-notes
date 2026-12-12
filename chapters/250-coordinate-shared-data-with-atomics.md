| [Previous: Read Binary Values with DataView](249-read-binary-values-with-dataview.md) | [Next: Navigate the Document with the DOM](251-navigate-the-document-with-the-dom.md) |
| --- | ---: |

# 250 - Coordinate Shared Data with Atomics

**Course section:** Binary data and typed arrays  
**Prerequisites:** Chapters 245 and 248, plus web workers.  
**Core idea:** `Atomics` performs coordinated operations on integer typed arrays backed by shared memory, helping workers avoid unsafe read-modify-write races.

## Shared memory basics

~~~js
const sharedBuffer = new SharedArrayBuffer(Int32Array.BYTES_PER_ELEMENT);
const sharedCounter = new Int32Array(sharedBuffer);
Atomics.store(sharedCounter, 0, 3);
console.log(Atomics.load(sharedCounter, 0));
~~~

`SharedArrayBuffer` memory can be accessed by multiple agents, such as the main thread and a worker. Browser use may require cross-origin isolation headers.

## Update a value atomically

~~~js
const previous = Atomics.add(sharedCounter, 0, 1);
console.log(previous, Atomics.load(sharedCounter, 0));
~~~

`Atomics.add` returns the value before the addition. Its read-and-update operation is indivisible relative to other atomic operations on that location.

## Wait and notify

~~~js
// Worker example: wait only on an Int32Array or BigInt64Array shared view.
const result = Atomics.wait(sharedCounter, 0, 0, 1000);
console.log(result);
~~~

Synchronous waiting is not allowed on the browser main thread. A worker can use `Atomics.wait`; another agent can wake waiters with `Atomics.notify`. Use message passing when shared memory is unnecessary.

## Solved review

1. **Which buffer type allows multiple workers to access the same memory?** `SharedArrayBuffer`.
2. **What does `Atomics.add` return?** The value before the atomic addition.
3. **Can the browser main thread call `Atomics.wait`?** No, use it in an appropriate worker context.

## Solved exercise

Increment a shared integer and print its new value:

~~~js
const buffer = new SharedArrayBuffer(4);
const value = new Int32Array(buffer);
Atomics.store(value, 0, 8);
Atomics.add(value, 0, 2);
console.log(Atomics.load(value, 0));
~~~

The new value is `10`.

## Solved coding challenge

Implement a safe claim-once flag using compare-and-exchange:

~~~js
const flag = new Int32Array(new SharedArrayBuffer(4));
const oldValue = Atomics.compareExchange(flag, 0, 0, 1);
const claimed = oldValue === 0;
console.log(claimed);
~~~

Only the agent that changes the flag from 0 to 1 sees the previous value `0` and claims it.

| [Previous: Read Binary Values with DataView](249-read-binary-values-with-dataview.md) | [Next: Navigate the Document with the DOM](251-navigate-the-document-with-the-dom.md) |
| --- | ---: |
## References

- [Atomics](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Atomics)
