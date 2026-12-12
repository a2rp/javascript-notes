| [Previous: Extend a Class with Inheritance](221-extend-a-class-with-inheritance.md) | [Learn the Asynchronous JavaScript Path](223-learn-the-asynchronous-javascript-path.md) |
| --- | ---: |

# 222 - Use Static Class Methods

**Course section:** Advanced objects  
**Prerequisites:** Chapters 211 to 221. You should understand classes, instances, and inheritance.  
**Core idea:** A static method belongs to the class itself, not to instances created from that class.

## Call a static method on its class

~~~js
class TextTools {
    static shorten(text, limit) {
        return text.length <= limit ? text : `${text.slice(0, limit)}...`;
    }
}

console.log(TextTools.shorten("JavaScript notes", 10));
~~~

Call it with `TextTools.shorten(...)`. It is not an instance method, so `new TextTools().shorten(...)` is not available.

## Static methods do not receive an instance

A static method's `this` depends on the call receiver, usually the class object. It cannot read instance fields unless an instance is passed in:

~~~js
class Circle {
    constructor(radius) {
        this.radius = radius;
    }

    static fromDiameter(diameter) {
        return new this(diameter / 2);
    }
}

const circle = Circle.fromDiameter(10);
console.log(circle.radius);
~~~

The result is `5`. `new this(...)` allows a subclass call to construct that subclass when appropriate.

## Static fields and inheritance

~~~js
class Message {
    static category = "general";
}

class Alert extends Message {}
console.log(Alert.category);
~~~

Static properties can be looked up through the class inheritance chain. A subclass can define its own static method with the same name to override lookup.

## Choose instance or static behavior

- Use an instance method when an operation depends on one object's fields.
- Use a static method for class-level utilities, factories, or operations that do not need one existing instance.
- Keep a function outside the class when it has no meaningful relationship to that class.

## Solved review

1. **Where is a static method called?** On the class, such as `TextTools.shorten()`.
2. **Can an instance call it by default?** No.
3. **What is a common static-method use?** A factory that creates and returns an instance.

## Solved exercise

Add a static method that converts minutes into seconds:

~~~js
class TimeTools {
    static toSeconds(minutes) {
        return minutes * 60;
    }
}

console.log(TimeTools.toSeconds(3));
~~~

The result is `180`.

## Solved coding challenge

Create a class with a static factory that builds a valid non-negative counter:

~~~js
class Counter {
    constructor(start) {
        this.value = start;
    }

    static create(start = 0) {
        const safeStart = Number.isFinite(start) && start >= 0 ? start : 0;
        return new this(safeStart);
    }
}

console.log(Counter.create(-4).value);
console.log(Counter.create(7).value);
~~~

The outputs are `0` and `7`.


| [Previous: Extend a Class with Inheritance](221-extend-a-class-with-inheritance.md) | [Learn the Asynchronous JavaScript Path](223-learn-the-asynchronous-javascript-path.md) |
| --- | ---: |
## References

- [static](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/static)
