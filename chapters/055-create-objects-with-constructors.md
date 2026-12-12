# Chapter 055 - Create Objects with Constructors

| Previous | Next |
| --- | --- |
| [Display JavaScript Objects](054-display-javascript-objects.md) | [Understand JavaScript Scope](056-understand-javascript-scope.md) |

An object literal is a clear way to create one object. When several objects need the same kinds of properties and methods, a constructor function can create instances from a shared pattern.

## Define and call a constructor

Constructor functions conventionally begin with a capital letter and are called with new:

~~~js
function Book(title, author) {
    this.title = title;
    this.author = author;
}

const firstBook = new Book("Small Steps", "Ari");
const secondBook = new Book("Bright Ideas", "Mina");

console.log(firstBook.title); // Small Steps
console.log(secondBook.author); // Mina
~~~

When new calls the function, JavaScript creates an object, uses that object as this while the constructor runs, then returns the new object.

## Add default values

~~~js
function Learner(name, course = "JavaScript") {
    this.name = name;
    this.course = course;
}

const ari = new Learner("Ari");
const mina = new Learner("Mina", "HTML");

console.log(ari.course); // JavaScript
console.log(mina.course); // HTML
~~~

Parameters make each instance configurable. Defaults are used when an argument is omitted or undefined.

## Add methods

~~~js
function Timer(label, seconds) {
    this.label = label;
    this.seconds = seconds;
    this.describe = function () {
        return this.label + ": " + this.seconds + " seconds";
    };
}

const timer = new Timer("Focus", 25);
console.log(timer.describe()); // Focus: 25 seconds
~~~

For many instances, placing a new function on every instance uses more memory. Later, prototypes provide a way to share methods. This chapter focuses on the constructor pattern itself.

## Constructor functions need new

~~~js
function Badge(label) {
    this.label = label;
}

const badge = new Badge("Starter");
console.log(badge.label); // Starter
~~~

Calling Badge("Starter") without new is not equivalent. In strict mode, this is undefined inside the plain call and assigning this.label fails. Always use new with a constructor function.

## Common mistakes

- Forgetting new means no new instance is created.
- Use a capitalized name by convention to signal that a function is a constructor.
- Constructor functions initialize properties. They should not print the object as their main result.
- Prefer object literals for one-off objects; use constructors when a repeated shape is useful.

## Exercises with solutions

### Exercise 1

Create a Movie constructor that stores a title and year.

~~~js
function Movie(title, year) {
    this.title = title;
    this.year = year;
}

const film = new Movie("Open Sky", 2024);
console.log(film.title); // Open Sky
~~~

### Exercise 2

Give every Note a default color of blue.

~~~js
function Note(text, color = "blue") {
    this.text = text;
    this.color = color;
}

const note = new Note("Review objects");
console.log(note.color); // blue
~~~

### Exercise 3

Create two separate instances and change one without changing the other.

~~~js
function Counter(value) {
    this.value = value;
}

const left = new Counter(1);
const right = new Counter(1);
left.value += 1;

console.log(left.value); // 2
console.log(right.value); // 1
~~~

## Coding challenge - Create reusable task records

Write a Task constructor with title, complete defaulting to false, and a method that marks the task complete:

~~~js
function Task(title) {
    this.title = title;
    this.complete = false;
    this.finish = function () {
        this.complete = true;
    };
}

const task = new Task("Practice constructors");
task.finish();
console.log(task.title); // Practice constructors
console.log(task.complete); // true
~~~

## Key takeaways

- Constructor functions describe a reusable object shape.
- Call a constructor with new to create an instance.
- this inside a constructor is the new object being initialized.
- Use object literals for one-off data and constructors for repeated patterns.

| Previous | Next |
| --- | --- |
| [Display JavaScript Objects](054-display-javascript-objects.md) | [Understand JavaScript Scope](056-understand-javascript-scope.md) |
## References

- [Constructor functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects#using_a_constructor_function)
