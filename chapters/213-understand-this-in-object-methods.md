| [Previous: Define Objects to Describe Data](212-define-objects-to-describe-data.md) | [Next: Iterate Over Object Properties](214-iterate-over-object-properties.md) |
| --- | ---: |

# 213 - Understand this in Object Methods

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055 and 203.  
**Core idea:** In a method call, `this` usually refers to the object before the dot. The call expression matters more than where the method was defined.

## Method receiver

~~~js
const playlist = {
    title: "Focus",
    songs: 12,
    describe() {
        return `${this.title} has ${this.songs} songs`;
    },
};

console.log(playlist.describe());
~~~

The receiver is `playlist` because the call is `playlist.describe()`.

## A nested object becomes the receiver

~~~js
const library = {
    name: "City Library",
    section: {
        name: "Science",
        describe() {
            return this.name;
        },
    },
};

console.log(library.section.describe());
~~~

The result is `Science`. The immediate receiver is `library.section`.

## Preserve a receiver in a callback

~~~js
const meter = {
    value: 3,
    read() {
        return this.value;
    },
};

const readMeter = () => meter.read();
console.log(readMeter());
~~~

A wrapper keeps the method call attached to the object. `meter.read.bind(meter)` is another option. An arrow function used as the object's method would not acquire `meter` as its `this`.

## Solved review

1. **What is `this` in `library.section.describe()`?** `library.section`.
2. **What happens if a method is extracted and called plainly?** Its original receiver is lost.
3. **Does an arrow method have its own receiver?** No.

## Solved exercise

Create a method that reads the object's `label`:

~~~js
const badge = {
    label: "Verified",
    getLabel() {
        return this.label;
    },
};

console.log(badge.getLabel());
~~~

The result is `Verified`.

## Solved coding challenge

Make an object method work as a callback without losing its receiver:

~~~js
const score = {
    value: 42,
    show() {
        return this.value;
    },
};

const callback = score.show.bind(score);
console.log(callback());
~~~

The result is `42`.


| [Previous: Define Objects to Describe Data](212-define-objects-to-describe-data.md) | [Next: Iterate Over Object Properties](214-iterate-over-object-properties.md) |
| --- | ---: |
## References

- [this operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
