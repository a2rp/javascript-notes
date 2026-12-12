| [Previous: Explore Advanced JavaScript Modules](279-explore-advanced-javascript-modules.md) | [Next: Work with npm Packages](281-work-with-npm-packages.md) |
| --- | ---: |

# 280 - Run JavaScript with Node.js

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** JavaScript functions, modules, and asynchronous code.  
**Core idea:** Node.js runs JavaScript outside the browser and provides APIs for files, processes, networking, and server-side programs.

## Run a script

Create `hello.js`:

~~~js
console.log("Hello from Node.js");
~~~

Run it in a terminal:

~~~sh
node hello.js
~~~

Check the installed runtime with `node --version`. Node versions have different feature support, so check the project's required version when using newer language features.

## Browser globals are not always available

~~~js
console.log(typeof document);
console.log(typeof process);
~~~

In a normal Node program, `document` is not provided because there is no browser page. Node provides objects such as `process`, but the exact globals depend on the module context and runtime.

## Read a file with a built-in module

~~~js
import { readFile } from "node:fs/promises";

const text = await readFile("./notes.txt", "utf8");
console.log(text);
~~~

For ES module syntax in `.js` files, configure the package as an ES module or use the appropriate `.mjs` extension. File APIs and server APIs are environment capabilities, not part of the ECMAScript language itself.

## Use environment variables

~~~js
const port = Number(process.env.PORT ?? 3000);
console.log(`Server port: ${port}`);
~~~

Do not commit secrets or credentials into source files. Environment variables are one way to provide configuration to a process.

## Keep the event loop responsive

Node can handle many asynchronous operations, but long synchronous CPU work blocks its event loop. Use asynchronous I/O for ordinary file and network work. Move genuinely heavy CPU work to worker threads or another process when needed.

## Solved review

1. **What does Node.js provide?** A runtime for JavaScript outside the browser plus APIs for system and server tasks.
2. **Can a Node script always use `document.querySelector`?** No, `document` belongs to a browser DOM environment.
3. **Why avoid long synchronous work in a server handler?** It can block other work scheduled on the event loop.

## Solved exercise

Write a script that reports the current working directory:

~~~js
console.log(process.cwd());
~~~

`process.cwd()` returns the directory from which the Node process was started.

## Solved coding challenge

Read a text file and handle a missing-file error:

~~~js
import { readFile } from "node:fs/promises";

try {
    const text = await readFile("./message.txt", "utf8");
    console.log(text.trim());
} catch (error) {
    if (error.code === "ENOENT") {
        console.error("message.txt was not found");
    } else {
        throw error;
    }
}
~~~

The program handles the expected missing-file case and lets unexpected errors remain visible.

| [Previous: Explore Advanced JavaScript Modules](279-explore-advanced-javascript-modules.md) | [Next: Work with npm Packages](281-work-with-npm-packages.md) |
| --- | ---: |
## References

- [Node.js getting started](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)
