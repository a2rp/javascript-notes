# Chapter 053 - Understand this in Object Methods

| Previous | Next |
| --- | --- |
| [Add Behavior with Object Methods](052-add-behavior-with-object-methods.md) | [Display JavaScript Objects](054-display-javascript-objects.md) |

The this keyword gives a function access to the value associated with its current call. In a method called through an object, this usually refers to the object before the dot.

## this in a method call

~~~js
const learner = {
    name: "Ari",
    introduce() {
        return "I am " + this.name + ".";
    },
};

console.log(learner.introduce()); // I am Ari.
~~~

The call learner.introduce() sets this to learner for that call. This lets one method use the object's current property values.

## Read and update object state

~~~js
const meter = {
    value: 5,
    increase(amount) {
        this.value += amount;
        return this.value;
    },
};

console.log(meter.increase(3)); // 8
console.log(meter.value); // 8
~~~

## The call site matters

If a method is assigned to a different object, calling it through that object changes what this refers to:

~~~js
const first = {
    name: "First",
    showName() {
        return this.name;
    },
};

const second = { name: "Second" };
second.showName = first.showName;

console.log(first.showName()); // First
console.log(second.showName()); // Second
~~~

The function definition alone does not permanently bind this to first. The object used to make the call determines it.

## A detached method loses its object call

~~~js
const profile = {
    name: "Mina",
    getName() {
        return this.name;
    },
};

const readName = profile.getName;
~~~

Calling readName() is no longer a method call through profile. In strict mode, this is undefined in a plain function call, so trying to read this.name throws an error. Keep the method call attached to its object, or later learn bind, call, and apply for deliberate context control.

## Arrow functions and this

Arrow functions do not create their own this. They use this from the surrounding scope. For object methods that need the object as this, use method syntax:

~~~js
const device = {
    label: "Sensor",
    describe() {
        return this.label;
    },
};

console.log(device.describe()); // Sensor
~~~

An arrow property is still a function property, but this inside it comes from outside the object:

~~~js
const example = {
    label: "Sensor",
    describe: () => this.label,
};
~~~

Avoid this pattern when the function needs to read example.label.

## Common mistakes

- this is based on how a function is called, not only where it was written.
- Calling a saved method as a plain function can lose its object context.
- Arrow functions do not get a new this from the object call.
- Use this inside an object method when the method should work with that object's current values.

## Exercises with solutions

### Exercise 1

What does display return when called through card?

~~~js
const card = {
    title: "JS",
    display() {
        return this.title;
    },
};

console.log(card.display()); // JS
~~~

### Exercise 2

Complete the method so it adds points to the current score.

~~~js
const game = {
    score: 10,
    add(points) {
        this.score += points;
        return this.score;
    },
};

console.log(game.add(4)); // 14
~~~

### Exercise 3

What are the two returned names?

~~~js
const one = { name: "One" };
const two = {
    name: "Two",
    read() {
        return this.name;
    },
};

one.read = two.read;
console.log(two.read()); // Two
console.log(one.read()); // One
~~~

## Coding challenge - A reusable status panel

Create an object whose method returns a sentence using its title and status. The solved method reads this from the call's object:

~~~js
const panel = {
    title: "Build",
    status: "complete",
    summary() {
        return this.title + " is " + this.status + ".";
    },
};

console.log(panel.summary()); // Build is complete.
~~~

## Key takeaways

- In an object method call, this refers to the object used before the dot.
- The same function can observe different objects when called through different objects.
- A detached method no longer receives the original object as this.
- Arrow functions inherit this from their surrounding scope.

| Previous | Next |
| --- | --- |
| [Add Behavior with Object Methods](052-add-behavior-with-object-methods.md) | [Display JavaScript Objects](054-display-javascript-objects.md) |
## References

- [this operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
