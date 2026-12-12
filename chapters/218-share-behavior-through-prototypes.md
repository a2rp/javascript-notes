| [Previous: Protect Objects from Changes](217-protect-objects-from-changes.md) | [Next: Review the JavaScript Object Reference](219-review-javascript-object-reference.md) |
| --- | ---: |

# 218 - Share Behavior Through Prototypes

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055 and 211 to 217.  
**Core idea:** Objects can inherit property lookup from a prototype. JavaScript follows a prototype chain when a property is not found directly on the object.

## Prototype lookup

~~~js
const sharedMethods = {
    describe() {
        return `Record: ${this.name}`;
    },
};

const record = Object.create(sharedMethods);
record.name = "Alpha";
console.log(record.describe());
~~~

`describe` is not an own property of `record`; lookup finds it on `sharedMethods`. Inside the call, `this` is still `record`.

## Own and inherited properties

~~~js
console.log(Object.hasOwn(record, "name"));
console.log(Object.hasOwn(record, "describe"));
console.log("describe" in record);
~~~

The results are `true`, `false`, and `true`. `in` checks the whole prototype chain.

## Constructor prototype

~~~js
function Sensor(label) {
    this.label = label;
}

Sensor.prototype.readLabel = function () {
    return this.label;
};

const sensor = new Sensor("Room A");
console.log(sensor.readLabel());
~~~

Instances share the `readLabel` method through their common prototype rather than each receiving a separate method.

## Avoid prototype surprises

- Prefer object literals for ordinary data records.
- Use `Object.create(null)` for a plain dictionary without inherited object names.
- Avoid changing built-in prototypes in application code.
- Do not use `__proto__` as a general data key; use safe own-property checks and modern object APIs.

## Solved review

1. **Where does lookup continue when an own property is absent?** Along the prototype chain.
2. **Does an inherited method become an own property automatically?** No.
3. **What does `Object.getPrototypeOf(value)` return?** The object's direct prototype.

## Solved exercise

Create an object that inherits a method and has its own data:

~~~js
const actions = { ready() { return `${this.name} is ready`; } };
const task = Object.create(actions);
task.name = "Build";
console.log(task.ready());
~~~

The result is `Build is ready`.

## Solved coding challenge

Create two objects that share one prototype method:

~~~js
const shared = { kind() { return this.type; } };
const first = Object.create(shared);
const second = Object.create(shared);
first.type = "image";
second.type = "audio";
console.log(first.kind(), second.kind());
~~~

The results are `image` and `audio`.


| [Previous: Protect Objects from Changes](217-protect-objects-from-changes.md) | [Next: Review the JavaScript Object Reference](219-review-javascript-object-reference.md) |
| --- | ---: |
## References

- [Inheritance and the prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain)
