| [Previous: Review the JavaScript Object Reference](219-review-javascript-object-reference.md) | [Next: Extend a Class with Inheritance](221-extend-a-class-with-inheritance.md) |
| --- | ---: |

# 220 - Build Objects with Classes

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055 and 211 to 220.  
**Core idea:** A class defines a constructor and shared instance methods. Calling a class requires `new`.

## Define and instantiate a class

~~~js
class Book {
    constructor(title, pages) {
        this.title = title;
        this.pages = pages;
    }

    describe() {
        return `${this.title} has ${this.pages} pages`;
    }
}

const fieldGuide = new Book("Field Guide", 80);
console.log(fieldGuide.describe());
~~~

The constructor initializes each instance. `describe` is shared on `Book.prototype`.

## Class details

- Class declarations are not usable before their declaration is evaluated.
- A class must be called with `new`.
- Class bodies run in strict mode.
- Methods are non-enumerable prototype methods.
- A class is syntax over JavaScript's prototype system, not a separate object model.

## Getters and static methods preview

~~~js
class Circle {
    constructor(radius) {
        this.radius = radius;
    }

    get area() {
        return Math.PI * this.radius ** 2;
    }
}
~~~

The instance reads `circle.area` like a property. Static methods belong to the class itself and are covered in a later chapter.

## Solved review

1. **How do you create a class instance?** Use `new ClassName(...)`.
2. **Where is an ordinary instance method stored?** On the class prototype.
3. **Can a class be called like a regular function?** No, it requires `new`.

## Solved exercise

Create a `Course` class with a title and a description method:

~~~js
class Course {
    constructor(title) {
        this.title = title;
    }

    describe() {
        return `Course: ${this.title}`;
    }
}

console.log(new Course("JavaScript Basics").describe());
~~~

The result is `Course: JavaScript Basics`.

## Solved coding challenge

Create a class that tracks task completion and can return a readable state:

~~~js
class Task {
    constructor(title) {
        this.title = title;
        this.complete = false;
    }

    finish() {
        this.complete = true;
    }

    status() {
        return `${this.title}: ${this.complete ? "done" : "open"}`;
    }
}

const task = new Task("Read notes");
task.finish();
console.log(task.status());
~~~

The result is `Read notes: done`.


| [Previous: Review the JavaScript Object Reference](219-review-javascript-object-reference.md) | [Next: Extend a Class with Inheritance](221-extend-a-class-with-inheritance.md) |
| --- | ---: |
## References

- [Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
