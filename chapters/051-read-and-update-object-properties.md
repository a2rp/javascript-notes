# Chapter 051 - Read and Update JavaScript Object Properties

| Previous | Next |
| --- | --- |
| [Create and Read JavaScript Objects](050-create-and-read-javascript-objects.md) | [Add Behavior with Object Methods](052-add-behavior-with-object-methods.md) |

An object property is a named piece of data stored on an object. This chapter practices reading, adding, changing, deleting, and checking properties, including properties inside nested objects.

## Read a property

Use dot notation when the property name is a normal identifier:

~~~js
const learner = {
    name: "Mina",
    level: 2,
};

console.log(learner.name); // Mina
console.log(learner.level); // 2
~~~

Use bracket notation when a property name contains spaces or punctuation, or when its name is stored in a variable:

~~~js
const settings = {
    "color mode": "dark",
    "items-per-page": 12,
};

console.log(settings["color mode"]); // dark

const selectedSetting = "items-per-page";
console.log(settings[selectedSetting]); // 12
~~~

With dot notation, settings.selectedSetting means the literal property named selectedSetting. Brackets evaluate the variable and use its value as the key.

## Missing properties and undefined

Reading a property that is not present returns undefined:

~~~js
const book = { title: "Small Steps" };

console.log(book.author); // undefined
console.log(book.author === undefined); // true
~~~

Check whether an object owns a property with Object.hasOwn:

~~~js
const account = { name: "Mina", active: false };

console.log(Object.hasOwn(account, "name")); // true
console.log(Object.hasOwn(account, "email")); // false
~~~

This distinction matters when a property exists with the value undefined, false, 0, or an empty string. Those values are not the same as a missing property.

## Add and change properties

Assigning to a key creates it if it is new, or replaces the existing value:

~~~js
const profile = { name: "Mina" };

profile.city = "Pune";
profile["favorite language"] = "JavaScript";
profile.name = "Mina Rao";

console.log(profile);
// { name: "Mina Rao", city: "Pune", "favorite language": "JavaScript" }
~~~

Use a variable as a dynamic property key with bracket notation:

~~~js
const score = {};
const round = "roundOne";

score[round] = 8;
score.roundTwo = 10;

console.log(score); // { roundOne: 8, roundTwo: 10 }
~~~

## Remove a property

The delete operator removes a property:

~~~js
const draft = {
    title: "Release notes",
    temporaryLabel: "work in progress",
};

delete draft.temporaryLabel;
console.log(Object.hasOwn(draft, "temporaryLabel")); // false
~~~

Use delete for a property you no longer want. Assigning undefined leaves the property present:

~~~js
const item = { label: "Notebook" };
item.label = undefined;

console.log(Object.hasOwn(item, "label")); // true
~~~

## Read nested properties

An object can contain another object. Follow one key at a time:

~~~js
const lesson = {
    title: "Object properties",
    author: {
        name: "Mina",
        city: "Pune",
    },
};

console.log(lesson.author.name); // Mina
console.log(lesson["author"]["city"]); // Pune
~~~

If an intermediate value is missing, continuing to read from it causes an error:

~~~js
const response = {};
console.log(response.author?.name); // undefined
~~~

Optional chaining ?. stops safely when the value before it is null or undefined. Use it when missing nested data is an expected possibility.

## Objects are shared by reference

When an object is assigned to another variable, both variables refer to the same object:

~~~js
const original = { count: 1 };
const sameObject = original;

sameObject.count = 2;
console.log(original.count); // 2
~~~

This is different from copying a primitive value. A later chapter can explore ways to make object copies.

## Common mistakes

- Use brackets for a key stored in a variable. object.keyName looks for the literal key keyName.
- Check for a property's existence with Object.hasOwn when undefined could be a real stored value.
- Do not confuse a missing nested value with an empty object. Use optional chaining when an intermediate value might be absent.
- delete object.key removes a property. Setting it to undefined does not.

## Exercises with solutions

### Exercise 1

Read the name and points properties from this object.

~~~js
const player = { name: "Ari", points: 14 };
~~~

~~~js
console.log(player.name); // Ari
console.log(player.points); // 14
~~~

### Exercise 2

Read the property whose name is stored in key.

~~~js
const device = { brand: "Nova", model: "N3" };
const key = "model";
~~~

~~~js
console.log(device[key]); // N3
~~~

### Exercise 3

Add an email property and change the user's city to Jaipur.

~~~js
const user = { name: "Dev", city: "Indore" };
~~~

~~~js
user.email = "dev@example.com";
user.city = "Jaipur";
console.log(user);
~~~

### Exercise 4

Remove draft and check whether published exists.

~~~js
const article = { title: "A small guide", draft: true, published: false };
~~~

~~~js
delete article.draft;
console.log(Object.hasOwn(article, "published")); // true
~~~

## Coding challenge - Update a learner profile

Start with the supplied profile. Add a course property using a variable key, update the learner's city, remove temporaryCode, and print the course and whether temporaryCode remains.

~~~js
const learnerProfile = {
    name: "Sam",
    city: "Bhopal",
    temporaryCode: "TRY-1",
};

const newProperty = "course";

learnerProfile[newProperty] = "JavaScript";
learnerProfile.city = "Surat";
delete learnerProfile.temporaryCode;

console.log(learnerProfile.course); // JavaScript
console.log(learnerProfile.city); // Surat
console.log(Object.hasOwn(learnerProfile, "temporaryCode")); // false
~~~

## Key takeaways

- Dot notation reads ordinary named properties.
- Bracket notation handles dynamic keys and names that are not identifiers.
- Assignment adds a new property or changes an existing one.
- delete removes a property, while Object.hasOwn checks whether it exists directly on the object.
- Optional chaining safely reads a nested property that may be absent.

| Previous | Next |
| --- | --- |
| [Create and Read JavaScript Objects](050-create-and-read-javascript-objects.md) | [Add Behavior with Object Methods](052-add-behavior-with-object-methods.md) |
## References

- [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
