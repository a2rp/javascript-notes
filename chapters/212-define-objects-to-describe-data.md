| [Previous: Explore the JavaScript Object Learning Path](211-explore-the-javascript-object-learning-path.md) | [Next: Understand this in Object Methods](213-understand-this-in-object-methods.md) |
| --- | ---: |

# 212 - Define Objects to Describe Data

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055.  
**Core idea:** Object literals are the clearest everyday way to group named data and behavior. Other construction tools solve more specific problems.

## Object literal

~~~js
const article = {
    title: "Learning Objects",
    minutes: 9,
    tags: ["javascript", "practice"],
    published: false,
};
~~~

Property names can be identifiers or quoted strings. Use bracket notation for a key that is stored in a variable:

~~~js
const field = "title";
console.log(article[field]);
~~~

## Methods and computed keys

~~~js
const actionName = "archive";
const documentItem = {
    title: "Draft",
    [actionName]() {
        return `${this.title} archived`;
    },
};

console.log(documentItem.archive());
~~~

Computed property names are evaluated when the object is created.

## Create objects with a prototype

~~~js
const sharedActions = {
    describe() {
        return `Item: ${this.name}`;
    },
};

const item = Object.create(sharedActions);
item.name = "Notebook";
console.log(item.describe());
~~~

`Object.create` is useful when intentionally choosing a prototype. For ordinary records, `{}` is simpler. `Object.create(null)` creates a dictionary without the usual object prototype.

## Read and update properties

Use dot notation for a known key and bracket notation for a key stored in a variable:

~~~js
const profile = { city: "Pune" };
const field = "city";
profile[field] = "Jaipur";
profile.active = true;
delete profile.active;
console.log(profile.city);
~~~

`Object.hasOwn(profile, "city")` checks whether the property belongs directly to the object, even when its value is `undefined`. The `in` operator also checks inherited properties.

## Solved review

1. **Which form is suitable for a normal record?** An object literal.
2. **How do you read a property whose key is in `field`?** `object[field]`.
3. **What does `Object.create(proto)` do?** It creates an object whose prototype is `proto`.
4. **Which notation reads a dynamic key?** Bracket notation, such as `object[key]`.

## Solved exercise

Create a product with a method returning its label:

~~~js
const product = {
    name: "Lamp",
    price: 35,
    label() {
        return `${this.name} - $${this.price}`;
    },
};

console.log(product.label());
~~~

The result is `Lamp - $35`.

## Solved coding challenge

Use a computed key to create a status action:

~~~js
const status = "review";
const request = {
    title: "Homepage copy",
    [status]() {
        return `${this.title} is under review`;
    },
};

console.log(request.review());
~~~

The result is `Homepage copy is under review`.


| [Previous: Explore the JavaScript Object Learning Path](211-explore-the-javascript-object-learning-path.md) | [Next: Understand this in Object Methods](213-understand-this-in-object-methods.md) |
| --- | ---: |
## References

- [Object initializer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer)
