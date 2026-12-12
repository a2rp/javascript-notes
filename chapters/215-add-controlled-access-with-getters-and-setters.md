| [Previous: Iterate Over Object Properties](214-iterate-over-object-properties.md) | [Next: Copy and Update Objects Safely](216-copy-and-update-objects-safely.md) |
| --- | ---: |

# 215 - Add Controlled Access with Getters and Setters

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055 and 213.  
**Core idea:** Getters and setters let property access run methods, which can compute a value or validate an update.

## A getter computes a property

~~~js
const rectangle = {
    width: 8,
    height: 5,
    get area() {
        return this.width * this.height;
    },
};

console.log(rectangle.area);
~~~

Read the getter like a property, without parentheses.

## A setter validates an update

~~~js
const user = {
    firstName: "Mina",
    lastName: "Rao",
    get fullName() {
        return `${this.firstName} ${this.lastName}`;
    },
    set fullName(value) {
        const parts = value.trim().split(/\s+/);
        this.firstName = parts[0] ?? "";
        this.lastName = parts.slice(1).join(" ");
    },
};

user.fullName = "Dev Shah";
~~~

Setters are useful when assignment should enforce a rule. Make validation clear; avoid surprising side effects in property access.

## Define accessors with descriptors

~~~js
const settings = {};
Object.defineProperty(settings, "summary", {
    enumerable: true,
    get() {
        return "Custom settings";
    },
});
~~~

Property descriptors can define getters, setters, enumerability, and writability.

## Solved review

1. **How do you read a getter named `area`?** `object.area`.
2. **What does a setter receive?** The value assigned to the property.
3. **When should you avoid a getter?** When reading it would cause surprising work or side effects.

## Solved exercise

Add a getter for a full item label:

~~~js
const item = {
    name: "Cable",
    code: "C7",
    get label() {
        return `${this.name} (${this.code})`;
    },
};

console.log(item.label);
~~~

The result is `Cable (C7)`.

## Solved coding challenge

Create a temperature object whose setter accepts only finite numbers:

~~~js
const reading = {
    _celsius: 0,
    get celsius() {
        return this._celsius;
    },
    set celsius(value) {
        if (Number.isFinite(value)) this._celsius = value;
    },
};

reading.celsius = 21;
reading.celsius = "warm";
console.log(reading.celsius);
~~~

The result is `21`; the invalid assignment is ignored.


| [Previous: Iterate Over Object Properties](214-iterate-over-object-properties.md) | [Next: Copy and Update Objects Safely](216-copy-and-update-objects-safely.md) |
| --- | ---: |
## References

- [Getter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)
