| [Previous: Check Your Advanced Function Skills](210-check-your-advanced-function-skills.md) | [Next: Define Objects to Describe Data](212-define-objects-to-describe-data.md) |
| --- | ---: |

# 211 - Explore the JavaScript Object Learning Path

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055. You should know object literals, properties, methods, and constructors.  
**Core idea:** JavaScript objects can be inspected, transformed, protected, and linked through prototypes. Classes provide syntax for constructing related objects.

## A map through object concepts

1. Define an object and choose a construction pattern.
2. Read, write, and enumerate its own properties.
3. Add controlled access with getters and setters.
4. Copy or update objects without confusing references.
5. Limit changes with object protection methods.
6. Understand prototype lookup and class syntax.

## Objects are references

~~~js
const original = { title: "Notes" };
const alias = original;
alias.title = "Updated notes";

console.log(original.title);
~~~

The output is `Updated notes` because both variables refer to the same object.

## Objects can contain behavior

~~~js
const task = {
    title: "Review",
    complete: false,
    markComplete() {
        this.complete = true;
    },
};

task.markComplete();
~~~

Properties describe data; methods describe operations that use or update that data.

## Know which tool solves which problem

- `Object.keys`, `Object.values`, and `Object.entries` inspect own enumerable properties.
- `Object.assign` and object spread make shallow copies.
- Getters and setters define property access behavior.
- `Object.freeze`, `Object.seal`, and `Object.preventExtensions` restrict different mutations.
- Prototypes provide shared lookup behavior; classes provide a common syntax for prototype-based construction.

## Solved review

1. **Does assigning an object to another variable copy it?** No. It copies the reference.
2. **Does object spread deeply copy nested objects?** No, it is shallow.
3. **Where are class instance methods usually stored?** On the class prototype, so instances can share them.

## Solved exercise

Create an object, then inspect its own keys:

~~~js
const settings = { theme: "dark", compact: true };
console.log(Object.keys(settings));
~~~

The result is `["theme", "compact"]`.

## Solved coding challenge

Build a small object that can return a summary and then protect it from new properties:

~~~js
const lesson = {
    title: "Objects",
    minutes: 12,
    summary() {
        return `${this.title} takes ${this.minutes} minutes`;
    },
};

console.log(lesson.summary());
Object.preventExtensions(lesson);
~~~

The summary is `Objects takes 12 minutes`; the object can no longer gain new properties.


| [Previous: Check Your Advanced Function Skills](210-check-your-advanced-function-skills.md) | [Next: Define Objects to Describe Data](212-define-objects-to-describe-data.md) |
| --- | ---: |
## References

- [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
