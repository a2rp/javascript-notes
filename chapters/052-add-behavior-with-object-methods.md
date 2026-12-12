# Chapter 052 - Add Behavior with Object Methods

| Previous | Next |
| --- | --- |
| [Read and Update JavaScript Object Properties](051-read-and-update-object-properties.md) | [Understand this in Object Methods](053-understand-this-in-object-methods.md) |

Objects can store functions alongside data. A function stored as an object property is commonly called a method. Methods let an object describe both what it knows and what it can do.

## Add a method

~~~js
const greeting = {
    message: "Welcome",
    sayHello: function () {
        console.log("Hello!");
    },
};

greeting.sayHello(); // Hello!
~~~

The method is called with the object name, a dot, the method name, and parentheses. Leaving off the parentheses refers to the function value rather than running it.

## Method shorthand

Object method shorthand omits the function keyword:

~~~js
const counter = {
    value: 0,
    increase() {
        this.value += 1;
        return this.value;
    },
};

console.log(counter.increase()); // 1
console.log(counter.increase()); // 2
~~~

The meaning of this is covered in the next chapter. For now, notice that the method reads and updates data belonging to its object.

## Methods can accept arguments

~~~js
const receipt = {
    subtotal: 40,
    addTax(rate) {
        return this.subtotal * (1 + rate);
    },
};

console.log(receipt.addTax(0.1)); // 44
~~~

Arguments allow the caller to provide information. A method can also return a value for later use:

~~~js
const temperature = {
    celsius: 20,
    toFahrenheit() {
        return (this.celsius * 9) / 5 + 32;
    },
};

const reading = temperature.toFahrenheit();
console.log(reading); // 68
~~~

## Update related data together

~~~js
const task = {
    title: "Write notes",
    complete: false,
    finish() {
        this.complete = true;
        return this.complete;
    },
};

task.finish();
console.log(task.complete); // true
~~~

Keep a method focused on the object's behavior. Prefer clear names such as finish, rename, calculateTotal, or describe.

## Add or replace a method later

A method is still a property, so it can be assigned like other properties:

~~~js
const toolbox = {};
toolbox.describe = function () {
    return "A small toolbox";
};

console.log(toolbox.describe()); // A small toolbox
~~~

Usually define a method in the object literal when its behavior is part of the object's design. Be careful when replacing properties because a method can be overwritten by another value.

## Common mistakes

- Calling object.method without parentheses does not invoke it.
- A method needs to be called on the object if its behavior relies on that object's state.
- Return a value when callers need to use the result. Logging alone does not provide a reusable result.
- Keep methods and their related data together so the object's purpose is easy to understand.

## Exercises with solutions

### Exercise 1

Create a method named announce that returns the message "Ready!".

~~~js
const station = {
    announce() {
        return "Ready!";
    },
};

console.log(station.announce()); // Ready!
~~~

### Exercise 2

Add a method that returns twice the stored number.

~~~js
const numberBox = {
    number: 7,
    doubled() {
        return this.number * 2;
    },
};

console.log(numberBox.doubled()); // 14
~~~

### Exercise 3

Write a method that changes a book's available property to false.

~~~js
const book = {
    title: "Learning Slowly",
    available: true,
    borrow() {
        this.available = false;
    },
};

book.borrow();
console.log(book.available); // false
~~~

## Coding challenge - Shopping basket

Create a basket with an items array and methods to add an item and count the items. Solve both methods:

~~~js
const basket = {
    items: [],
    add(item) {
        this.items.push(item);
        return this.items.length;
    },
    count() {
        return this.items.length;
    },
};

basket.add("Notebook");
basket.add("Pen");
console.log(basket.count()); // 2
~~~

## Key takeaways

- A method is a function stored on an object.
- Call a method with parentheses, and pass arguments when needed.
- Methods can read, update, and return values related to the object.
- Method shorthand is a concise way to define object behavior.

| Previous | Next |
| --- | --- |
| [Read and Update JavaScript Object Properties](051-read-and-update-object-properties.md) | [Understand this in Object Methods](053-understand-this-in-object-methods.md) |
## References

- [Method definitions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions)
