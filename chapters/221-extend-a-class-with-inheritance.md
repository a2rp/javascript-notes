| [Previous: Build Objects with Classes](220-build-objects-with-classes.md) | [Next: Use Static Class Methods](222-use-static-class-methods.md) |
| --- | ---: |

# 221 - Extend a Class with Inheritance

**Course section:** Advanced objects  
**Prerequisites:** Chapters 211 to 221.  
**Core idea:** `extends` creates a subclass that inherits behavior. A subclass constructor calls `super()` before using its own `this`.

## Extend a parent class

~~~js
class Message {
    constructor(text) {
        this.text = text;
    }

    read() {
        return this.text;
    }
}

class AlertMessage extends Message {
    constructor(text, level) {
        super(text);
        this.level = level;
    }

    describe() {
        return `${this.level}: ${this.read()}`;
    }
}

console.log(new AlertMessage("Saved", "Info").describe());
~~~

`AlertMessage` inherits `read`. `super(text)` calls the parent constructor and initializes the parent part of the instance.

## Override a method

~~~js
class Vehicle {
    move() {
        return "Moves forward";
    }
}

class Bicycle extends Vehicle {
    move() {
        return "Pedals forward";
    }
}
~~~

The subclass method replaces the inherited method for calls on a `Bicycle` instance. `super.move()` can invoke the parent implementation.

## Prefer simple composition where useful

Inheritance models an is-a relationship. If one object only needs to use a capability, passing that capability or composing objects can keep dependencies clearer.

## Solved review

1. **How does a child class inherit from a parent?** With `extends`.
2. **What must a child constructor do before using `this`?** Call `super()`.
3. **How can an overridden method call its parent version?** Use `super.methodName()`.

## Solved exercise

Create an `AdminUser` class that adds a permission to a base user:

~~~js
class User {
    constructor(name) {
        this.name = name;
    }
}

class AdminUser extends User {
    constructor(name, permission) {
        super(name);
        this.permission = permission;
    }
}

console.log(new AdminUser("Tess", "manage").permission);
~~~

The result is `manage`.

## Solved coding challenge

Override a formatting method and reuse the parent's title data:

~~~js
class Notice {
    constructor(title) {
        this.title = title;
    }

    format() {
        return this.title;
    }
}

class WarningNotice extends Notice {
    format() {
        return `Warning: ${super.format()}`;
    }
}

console.log(new WarningNotice("Low storage").format());
~~~

The result is `Warning: Low storage`.


| [Previous: Build Objects with Classes](220-build-objects-with-classes.md) | [Next: Use Static Class Methods](222-use-static-class-methods.md) |
| --- | ---: |
## References

- [extends](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends)
