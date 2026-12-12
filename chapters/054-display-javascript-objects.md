# Chapter 054 - Display JavaScript Objects

| Previous | Next |
| --- | --- |
| [Understand this in Object Methods](053-understand-this-in-object-methods.md) | [Create Objects with Constructors](055-create-objects-with-constructors.md) |

Objects group related data, but there are several ways to inspect and display that data. Choose a display format that suits the reader and the values being shown.

## Log an object while developing

~~~js
const course = {
    title: "JavaScript Basics",
    lessons: 12,
};

console.log(course);
~~~

Developer tools can show the object's properties in an expandable form. Logging is useful for debugging, but it is not a user interface.

## Build a readable string

~~~js
const learner = {
    name: "Ari",
    city: "Pune",
};

const message = learner.name + " lives in " + learner.city + ".";
console.log(message); // Ari lives in Pune.
~~~

Concatenation joins text with property values. You can use this technique to display only the fields that matter:

~~~js
const title = "Course: " + course.title;
const lessonCount = "Lessons: " + course.lessons;
console.log(title);
console.log(lessonCount);
~~~

## Convert an object to JSON text

JSON.stringify converts compatible object data into JSON text:

~~~js
const settings = {
    theme: "dark",
    notifications: true,
};

const jsonText = JSON.stringify(settings);
console.log(jsonText); // {"theme":"dark","notifications":true}
~~~

Whitespace can make JSON text easier for people to read:

~~~js
console.log(JSON.stringify(settings, null, 2));
~~~

JSON is a text format for data exchange. Some JavaScript values need special care: functions and undefined values are omitted from objects, and circular references cannot be stringified.

## Convert JSON text back to an object

~~~js
const savedText = '{"theme":"light","notifications":false}';
const savedSettings = JSON.parse(savedText);

console.log(savedSettings.theme); // light
~~~

Invalid JSON causes JSON.parse to throw an error. Parse only text that is expected to contain valid JSON, and handle errors when input may be malformed.

## Display selected fields in a list

~~~js
const learnerCard = {
    name: "Ari",
    course: "JavaScript",
    completed: 5,
};

const lines = [
    "Learner: " + learnerCard.name,
    "Course: " + learnerCard.course,
    "Completed: " + learnerCard.completed,
];

console.log(lines.join("\n"));
~~~

Pick fields deliberately instead of assuming every property is appropriate to display.

## Common mistakes

- Logging an object is for inspection, not a formatted message to a person.
- JSON.stringify returns a string, not a new object.
- JSON.parse expects valid JSON syntax, which is stricter than general JavaScript syntax.
- JSON does not preserve every JavaScript value, such as methods.

## Exercises with solutions

### Exercise 1

Create a sentence that includes a product's name and price.

~~~js
const product = { name: "Lamp", price: 25 };
console.log(product.name + " costs " + product.price + " credits.");
~~~

### Exercise 2

Convert the supplied object to JSON text.

~~~js
const point = { x: 4, y: 9 };
const text = JSON.stringify(point);
console.log(text); // {"x":4,"y":9}
~~~

### Exercise 3

Parse the JSON text and read its active value.

~~~js
const text = '{"active":true}';
const data = JSON.parse(text);
console.log(data.active); // true
~~~

## Coding challenge - Show a course card

Build a multi-line description from the course object, then create formatted JSON text for saving:

~~~js
const courseCard = {
    title: "Web Foundations",
    lessons: 18,
    level: "beginner",
};

const description =
    "Course: " + courseCard.title + "\n" +
    courseCard.lessons + " lessons for " + courseCard.level + " learners.";

const savedCourse = JSON.stringify(courseCard, null, 2);

console.log(description);
console.log(savedCourse);
~~~

## Key takeaways

- Use console logging to inspect objects while developing.
- Build readable strings by selecting and combining useful properties.
- JSON.stringify creates JSON text, and JSON.parse turns valid JSON text into data.
- JSON is not a complete copy of every JavaScript object feature.

| Previous | Next |
| --- | --- |
| [Understand this in Object Methods](053-understand-this-in-object-methods.md) | [Create Objects with Constructors](055-create-objects-with-constructors.md) |
## References

- [Object.prototype.toString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString)
