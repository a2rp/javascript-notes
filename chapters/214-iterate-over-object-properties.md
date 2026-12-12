| [Previous: Understand this in Object Methods](213-understand-this-in-object-methods.md) | [Next: Add Controlled Access with Getters and Setters](215-add-controlled-access-with-getters-and-setters.md) |
| --- | ---: |

# 214 - Iterate Over Object Properties

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055 and 213.  
**Core idea:** Use object helpers to inspect own enumerable properties, and choose deliberately whether inherited properties should be included.

   Get keys, values, or pairs

~~~js
const course = { title: "JavaScript", lessons: 20 };

console.log(Object.keys(course));
console.log(Object.values(course));
console.log(Object.entries(course));
~~~

These methods return arrays for the object's own enumerable string-keyed properties.

   Iterate with for...of

~~~js
for (const [key, value] of Object.entries(course)) {
    console.log(`${key}: ${value}`);
}
~~~

`for...of` loops over the array of pairs. `for...in` loops over enumerable string keys, including inherited enumerable properties, so check ownership when that matters:

~~~js
for (const key in course) {
    if (Object.hasOwn(course, key)) {
        console.log(key, course[key]);
    }
}
~~~

   Include symbol keys explicitly

`Object.keys` does not include symbol keys. Use `Reflect.ownKeys` when both string and symbol own keys are needed:

~~~js
const marker = Symbol("marker");
const data = { name: "Row", [marker]: true };
console.log(Reflect.ownKeys(data));
~~~

   Solved review

1. **Which helper returns key-value pairs?** `Object.entries`.
2. **Does `for...in` include inherited enumerable keys?** Yes.
3. **Which helper includes symbol keys?** `Reflect.ownKeys` includes all own keys.

   Solved exercise

Sum numeric values in an object:

~~~js
const inventory = { pens: 3, pads: 4, folders: 2 };
const count = Object.values(inventory).reduce((sum, value) => sum + value, 0);
console.log(count);
~~~

The result is `9`.

   Solved coding challenge

Convert an object's entries into readable lines:

~~~js
function describeFields(object) {
    return Object.entries(object).map(([key, value]) => `${key} = ${value}`);
}

console.log(describeFields({ mode: "quiet", retries: 2 }));
~~~

The result is `["mode = quiet", "retries = 2"]`.


| [Previous: Understand this in Object Methods](213-understand-this-in-object-methods.md) | [Next: Add Controlled Access with Getters and Setters](215-add-controlled-access-with-getters-and-setters.md) |
| --- | ---: |
## References

- [Enumerability and ownership of properties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties)
