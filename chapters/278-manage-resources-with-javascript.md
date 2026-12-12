| [Previous: Format Values for Locales with Intl](277-format-values-for-locales-with-intl.md) | [Next: Explore Advanced JavaScript Modules](279-explore-advanced-javascript-modules.md) |
| --- | ---: |

# 278 - Manage Resources with JavaScript

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** Blocks, classes, symbols, and error handling.  
**Core idea:** Resource management ensures resources such as locks, file handles, and temporary URLs are released when code stops using them.

## Clean up with `try...finally`

~~~js
const lock = acquireLock();
try {
    useSharedData(lock);
} finally {
    lock.release();
}
~~~

The `finally` block runs whether the work succeeds or throws. This pattern works in runtimes that do not support newer disposal syntax.

## Define a disposable resource

~~~js
class Connection {
    constructor(name) {
        this.name = name;
        this.closed = false;
    }

    query() {
        if (this.closed) throw new Error("Connection is closed");
        return `Query through ${this.name}`;
    }

    [Symbol.dispose]() {
        this.closed = true;
    }
}
~~~

An object implements the synchronous disposable protocol by providing `[Symbol.dispose]()`. Modern runtimes that support explicit resource management can use `using` to dispose such an object at the end of a block:

~~~js
function runReport() {
    using connection = new Connection("reporting");
    console.log(connection.query());
}
~~~

The `using` declaration has block scope, cannot be reassigned, and disposes the value when the scope exits, including during exceptions. Disposals happen in reverse declaration order.

## Asynchronous disposal

An asynchronously disposable object implements `[Symbol.asyncDispose]()` and is declared with `await using` in an async context or a module that supports top-level `await`.

~~~js
class AsyncConnection {
    async [Symbol.asyncDispose]() {
        await this.close();
    }
}

async function readReport() {
    await using connection = await openAsyncConnection();
    await connection.read();
}
~~~

Check runtime support before using the syntax in production. `DisposableStack` and `AsyncDisposableStack` can register cleanup actions when resources are chosen conditionally, but support is limited in some runtimes.

## Solved review

1. **Why use `finally` for cleanup?** It runs after the `try` body even when an error is thrown.
2. **What method does `using` call when leaving its scope?** `[Symbol.dispose]()`.
3. **What does `await using` expect?** A resource with an asynchronous disposal method such as `[Symbol.asyncDispose]()`.

## Solved exercise

Write a disposable timer wrapper:

~~~js
class TimerHandle {
    constructor(callback, delay) {
        this.id = setTimeout(callback, delay);
    }

    [Symbol.dispose]() {
        clearTimeout(this.id);
    }
}
~~~

Calling `timer[Symbol.dispose]()` cancels the timer. In a supported runtime, a block-scoped `using timer = ...` can do that automatically at scope exit.

## Solved coding challenge

Protect a lock with `try...finally`, which works without new syntax:

~~~js
function safelyRead(lock) {
    try {
        return lock.read();
    } finally {
        lock.release();
    }
}
~~~

The lock is released after a successful read or when `read()` throws.

| [Previous: Format Values for Locales with Intl](277-format-values-for-locales-with-intl.md) | [Next: Explore Advanced JavaScript Modules](279-explore-advanced-javascript-modules.md) |
| --- | ---: |
## References

- [FinalizationRegistry](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/FinalizationRegistry)
