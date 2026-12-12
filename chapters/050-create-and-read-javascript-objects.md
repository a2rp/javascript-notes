| [Previous: Model Data with JavaScript Objects](049-model-data-with-javascript-objects.md) | [Next: Read and Update Object Properties](051-read-and-update-object-properties.md) |
| --- | ---: |

# 050 - Create and Read JavaScript Objects

**Course section:** JavaScript objects  
**Prerequisites:** Chapters 001 to 049. You should know variables, arrays, and object basics.  
**Core idea:** An object literal uses braces to create a value made of named properties.

## Create an object literal

Write property key and value pairs between curly braces. Separate pairs with commas:

~~~js
const learner = {
    name: "Mina",
    city: "Bhopal",
    lessons: 4,
};

console.log(learner);
~~~

The keys name, city, and lessons identify their values.

## Use common property values

Object values can be different JavaScript types:

~~~js
const lesson = {
    title: "Object Basics",
    durationMinutes: 20,
    published: true,
    tags: ["objects", "javascript"],
    author: {
        name: "Arun",
        verified: false,
    },
};

console.log(lesson.tags[0]);
console.log(lesson.author.name);
~~~

Arrays and objects can be nested to describe related information.

## Read a property with dot notation

When a property name is a valid identifier, use a dot:

~~~js
const laptop = {
    brand: "Northstar",
    memoryGb: 16,
};

console.log(laptop.brand);
console.log(laptop.memoryGb);
~~~

Dot notation is concise and common for known property names.

## Read a property with bracket notation

Bracket notation accepts a string key:

~~~js
const settings = {
    "theme mode": "dark",
    "items-per-page": 20,
};

console.log(settings["theme mode"]);
console.log(settings["items-per-page"]);
~~~

Use bracket notation when a key contains spaces or punctuation.

## Read a property whose name is in a variable

Bracket notation can use a variable as the property key:

~~~js
const profile = {
    name: "Nikhil",
    role: "developer",
};

const selectedProperty = "role";
console.log(profile[selectedProperty]);
~~~

With dot notation, profile.selectedProperty means the property literally named selectedProperty. It does not use the variable's value.

## Create an empty object

An empty object can be created with braces:

~~~js
const preferences = {};
console.log(preferences);
~~~

You can also use the Object constructor, but the object literal is usually clearer:

~~~js
const preferences = {};
~~~

## Objects have identity

Two objects with the same properties are still two separate objects:

~~~js
const firstPoint = { x: 2, y: 3 };
const secondPoint = { x: 2, y: 3 };

console.log(firstPoint === secondPoint);
~~~

The result is false because the variables refer to different object instances. Comparing individual properties is a different operation:

~~~js
console.log(
    firstPoint.x === secondPoint.x &&
    firstPoint.y === secondPoint.y,
);
~~~

## Common mistakes

- Forgetting commas between property pairs.
- Using dot notation for a key that contains spaces.
- Writing a variable name in dot notation and expecting it to become a dynamic key.
- Assuming two separately created objects are equal with === just because their values match.
- Adding quote marks around a property value unintentionally, changing its type to string.

## Exercises with solutions

### Exercise 1 - Create a profile

Create an object with a name, role, and available status.

~~~js
const profile = {
    name: "Tara",
    role: "designer",
    available: true,
};

console.log(profile);
~~~

### Exercise 2 - Read a property

Read the title from a book object.

~~~js
const book = {
    title: "Everyday JavaScript",
    pages: 180,
};

console.log(book.title);
~~~

### Exercise 3 - Use a dynamic key

Use a variable to select which profile property to read.

~~~js
const member = {
    name: "Karan",
    city: "Indore",
};

const key = "city";
console.log(member[key]);
~~~

## Coding challenges with solutions

### Challenge 1 - Describe a workshop

Create a workshop object with a title, date label, seats, and an organizer object.

~~~js
const workshop = {
    title: "Build a Tiny App",
    dateLabel: "Saturday",
    seats: 18,
    organizer: {
        name: "Dev Club",
        city: "Mysuru",
    },
};

console.log(workshop.organizer.city);
~~~

### Challenge 2 - Read a chosen setting

Use a variable key to read a setting from an object.

~~~js
const displaySettings = {
    theme: "light",
    language: "English",
    density: "comfortable",
};

const settingName = "language";
console.log(displaySettings[settingName]);
~~~

### Challenge 3 - Compare object contents

Create two separate coordinate objects and compare their x and y values.

~~~js
const pointA = { x: 4, y: 9 };
const pointB = { x: 4, y: 9 };

const sameCoordinates =
    pointA.x === pointB.x && pointA.y === pointB.y;

console.log(pointA === pointB);
console.log(sameCoordinates);
~~~

## Review

- Object literals use braces and comma-separated key-value pairs.
- Values can be any type, including arrays and nested objects.
- Use dot notation for known identifier-like keys.
- Use bracket notation for dynamic keys or keys with spaces and punctuation.
- Separate object instances are not equal by identity just because their properties match.

| [Previous: Model Data with JavaScript Objects](049-model-data-with-javascript-objects.md) | [Next: Read and Update Object Properties](051-read-and-update-object-properties.md) |
| --- | ---: |
## References

- [Object initializer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer)
