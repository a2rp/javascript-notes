| [Previous: Run JavaScript with Node.js](280-run-javascript-with-nodejs.md) | [Next: Test JavaScript Functions](282-test-javascript-functions.md) |
| --- | ---: |

# 281 - Work with npm Packages

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** Chapter 280 and terminal basics.  
**Core idea:** npm helps projects install, use, and run JavaScript packages through project metadata and scripts.

## Create a project manifest

In a new project folder, initialize package metadata:

~~~sh
npm init -y
~~~

This creates a `package.json` file with project information and configuration. Read the file before publishing a package or sharing metadata.

## Install and import a package

~~~sh
npm install dayjs
~~~

Use the package from an ES module:

~~~js
import dayjs from "dayjs";

console.log(dayjs().format("YYYY-MM-DD"));
~~~

Dependencies are code your application uses. Development dependencies support tasks such as testing, linting, or bundling and are usually installed with `npm install --save-dev package-name`.

## Add project scripts

~~~json
{
    "scripts": {
        "start": "node src/index.js",
        "test": "node --test"
    }
}
~~~

Run a named script with `npm run start` or `npm test`. Scripts make common project commands easier to discover and repeat.

## Understand versions and dependencies

Package version ranges describe which releases may be installed. The lockfile records a resolved dependency tree for repeatable installs. Review package names, maintainers, permissions, and update notes before adding a dependency. A package can execute code during installation or at runtime.

Use `npm audit` as one signal about known dependency vulnerabilities. It does not prove that a project is secure or replace reviewing the dependency and its use.

## Solved review

1. **What does `package.json` contain?** Project metadata, dependencies, and scripts.
2. **What is a development dependency for?** Tools used during development, such as test runners or bundlers.
3. **Does an audit report guarantee security?** No, it only reports certain known issues and cannot replace review.

## Solved exercise

Add a script that prints a message:

~~~json
{
    "scripts": {
        "hello": "node hello.js"
    }
}
~~~

Put `console.log("Hello from npm");` in `hello.js`, then run `npm run hello`.

## Solved coding challenge

Create a tiny project script that prints the runtime version:

~~~json
{
    "scripts": {
        "runtime": "node -p process.version"
    }
}
~~~

Run `npm run runtime` to display the Node version used by the project.

| [Previous: Run JavaScript with Node.js](280-run-javascript-with-nodejs.md) | [Next: Test JavaScript Functions](282-test-javascript-functions.md) |
| --- | ---: |
## References

- [npm documentation](https://docs.npmjs.com/)
