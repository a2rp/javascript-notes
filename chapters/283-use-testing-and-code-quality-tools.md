| [Previous: Test JavaScript Functions](282-test-javascript-functions.md) | [Next: Store Browser Data with IndexedDB](284-store-browser-data-with-indexeddb.md) |
| --- | ---: |

# 283 - Use Testing and Code Quality Tools

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** Chapters 280 to 282 and npm basics.  
**Core idea:** Tests check behavior, linters find suspicious code patterns, formatters make layout consistent, and automation can run these checks for every change.

## Separate the tools' jobs

- A **test runner** executes test cases and reports pass or fail.
- A **linter** reports patterns that may be errors or make code harder to maintain.
- A **formatter** applies consistent whitespace and layout rules.
- **Coverage** estimates which code paths tests exercised. It does not prove correctness.

ESLint and Prettier are common tools. They solve different problems, though they can be configured to work together.

## Add repeatable commands

Example project scripts:

~~~json
{
    "scripts": {
        "test": "node --test",
        "lint": "eslint .",
        "format": "prettier . --write",
        "format:check": "prettier . --check"
    }
}
~~~

Run each task from the project folder:

~~~sh
npm test
npm run lint
npm run format:check
~~~

`--write` changes formatting. `--check` reports files that need formatting without changing them.

## Test at the right level

- **Unit tests** check a focused function or module.
- **Integration tests** check how modules or services work together.
- **End-to-end tests** exercise a user flow through the running application.

Start with unit tests for important behavior. Add higher-level tests for boundaries where integration failures would be costly. Avoid writing many fragile tests for implementation details.

## Run checks in continuous integration

A basic automated workflow can install project dependencies, run tests, lint source, and check formatting on each proposed change. The same commands should work locally and in the automated environment.

~~~text
install dependencies
run tests
run linter
check formatting
report success or failure
~~~

Do not treat a green check as proof that a program has no bugs. Review what the checks cover and add tests for important edge cases.

## Solved review

1. **How does linting differ from formatting?** Linting reports code patterns; formatting changes or checks code layout.
2. **Does high test coverage guarantee correctness?** No, coverage says which code ran, not whether the assertions were adequate.
3. **Why run checks in automation?** It gives each change consistent feedback before it is merged or released.

## Solved exercise

Add scripts for tests and formatting checks:

~~~json
{
    "scripts": {
        "test": "node --test",
        "format:check": "prettier . --check"
    }
}
~~~

Run `npm test` and `npm run format:check` to execute those project tasks.

## Solved coding challenge

Define a small quality gate as a shell sequence:

~~~sh
npm test && npm run lint && npm run format:check
~~~

The shell proceeds to each next command only when the preceding command succeeds. A project can run this same sequence in CI.

| [Previous: Test JavaScript Functions](282-test-javascript-functions.md) | [Next: Store Browser Data with IndexedDB](284-store-browser-data-with-indexeddb.md) |
| --- | ---: |
## References

- [ESLint documentation](https://eslint.org/docs/latest/)
