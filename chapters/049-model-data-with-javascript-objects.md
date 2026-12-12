| [Previous: Schedule Work with JavaScript Timers](048-schedule-work-with-javascript-timers.md) | [Next: Create and Read JavaScript Objects](050-create-and-read-javascript-objects.md) |
| --- | ---: |

# 049 - Model Data with JavaScript Objects

**Course section:** JavaScript objects  
**Prerequisites:** Chapters 001 to 048. You should know variables, arrays, functions, and values.  
**Core idea:** An object groups related values and behavior under named properties.

## Describe one thing with an object

Related details are easier to work with when they live together:

~~~js
const learner = {
    name: "Asha",
    city: "Surat",
    lessonsCompleted: 6,
};

console.log(learner.name);
~~~

The object represents one learner. Its properties describe information about that learner.

## Properties store values

Each property has a key and a value. Values can be strings, numbers, booleans, arrays, or other objects:

~~~js
const course = {
    title: "JavaScript Basics",
    active: true,
    chapters: ["Functions", "Objects"],
    teacher: {
        name: "Mira",
        city: "Pune",
    },
};

console.log(course.chapters[0]);
console.log(course.teacher.name);
~~~

Objects can model nested relationships.

## Methods store behavior

A method is a function stored as an object property:

~~~js
const timer = {
    seconds: 0,
    tick() {
        this.seconds += 1;
        return this.seconds;
    },
};

console.log(timer.tick());
~~~

This lets related data and behavior sit together. The this keyword is explored in a later chapter.

## Objects and arrays are different tools

Use an object to describe one thing with named properties. Use an array to hold an ordered list:

~~~js
const book = {
    title: "Small Steps",
    pages: 120,
};

const chapters = ["Start", "Practice", "Review"];

console.log(book.title);
console.log(chapters[1]);
~~~

Arrays can contain objects when you have a list of records:

~~~js
const tasks = [
    { title: "Read", done: true },
    { title: "Practice", done: false },
];

console.log(tasks[1].title);
~~~

## Objects can change

An object declared with const cannot be reassigned, but its properties can still be updated:

~~~js
const profile = {
    name: "Dev",
    points: 10,
};

profile.points += 5;
profile.city = "Agra";

console.log(profile);
~~~

const protects the variable binding. It does not freeze the object.

## Choose clear object shapes

Use property names that explain what each value means:

~~~js
const order = {
    itemName: "Notebook",
    quantity: 2,
    unitPrice: 45,
};

const total = order.quantity * order.unitPrice;
console.log(total);
~~~

Clear names make later calculations easier to understand.

## Common mistakes

- Using an array index when the value is stored under an object key.
- Expecting object properties to be automatically ordered like array positions.
- Forgetting that an object property can itself hold another object.
- Thinking const makes every nested value immutable.
- Putting unrelated values into one object without a clear reason.

## Exercises with solutions

### Exercise 1 - Describe a device

Create an object with a brand, model, and poweredOn value.

~~~js
const device = {
    brand: "Nova",
    model: "Mini",
    poweredOn: false,
};

console.log(device);
~~~

### Exercise 2 - Read a nested value

Read the first chapter title from a course object.

~~~js
const course = {
    chapters: ["Functions", "Objects", "Scope"],
};

console.log(course.chapters[0]);
~~~

### Exercise 3 - Add behavior

Create an object with a count and a method that increases it.

~~~js
const counter = {
    value: 0,
    increase() {
        this.value += 1;
    },
};

counter.increase();
console.log(counter.value);
~~~

## Coding challenges with solutions

### Challenge 1 - Build a product total

Create an object for a product and calculate its total price after quantity.

~~~js
const product = {
    name: "Pen",
    unitPrice: 12,
    quantity: 5,
};

const totalPrice = product.unitPrice * product.quantity;
console.log(product.name + " total:", totalPrice);
~~~

### Challenge 2 - Summarize a reading list

Create an array of book objects and print the title of each book.

~~~js
const books = [
    { title: "First Steps", pages: 80 },
    { title: "Clear Ideas", pages: 120 },
];

for (const book of books) {
    console.log(book.title);
}
~~~

### Challenge 3 - Update a progress record

Increase the completed lesson count on a learner object and print the updated value.

~~~js
const learner = {
    name: "Ravi",
    completedLessons: 4,
};

learner.completedLessons += 1;
console.log(learner.completedLessons);
~~~

## Review

- Objects group related information under property names.
- A property stores a value, while a method stores a function.
- Objects can contain arrays and other objects.
- Arrays represent ordered lists, and objects represent named details.
- A const object can still have its properties changed.

| [Previous: Schedule Work with JavaScript Timers](048-schedule-work-with-javascript-timers.md) | [Next: Create and Read JavaScript Objects](050-create-and-read-javascript-objects.md) |
| --- | ---: |
## References

- [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
