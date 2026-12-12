| [Previous: Add Controlled Access with Getters and Setters](215-add-controlled-access-with-getters-and-setters.md) | [Next: Protect Objects from Changes](217-protect-objects-from-changes.md) |
| --- | ---: |

# 216 - Copy and Update Objects Safely

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055 and 213 to 215.  
**Core idea:** Assignment shares an object reference. Object spread and `Object.assign` make shallow copies, while deletion and merging change specific properties.

## Assignment does not copy

~~~js
const first = { status: "draft" };
const second = first;
second.status = "published";

console.log(first.status);
~~~

Both variables point to the same object, so the result is `published`.

## Make a shallow copy

~~~js
const original = { title: "Guide", published: false };
const copy = { ...original, published: true };

console.log(original.published);
console.log(copy.published);
~~~

The original remains unchanged. `Object.assign` can copy enumerable own properties into a target too:

~~~js
const updated = Object.assign({}, original, { published: true });
~~~

## Nested values are still shared

~~~js
const source = { settings: { theme: "light" } };
const shallow = { ...source };
shallow.settings.theme = "dark";
console.log(source.settings.theme);
~~~

The nested object is shared, so the result is `dark`. Spread is not a deep copy. Choose a deliberate cloning strategy when nested independence is required.

## Remove or merge properties

~~~js
const { internalNote, ...publicRecord } = {
    name: "Kai",
    internalNote: "review later",
};
~~~

Rest syntax creates a new object without the removed property. Spread order matters when merging: a later property with the same key wins.

## Solved review

1. **Does `const copy = original` clone an object?** No, it copies the reference.
2. **Is spread a deep copy?** No, it copies only the outer object's own enumerable properties.
3. **Which duplicate wins in `{ ...a, ...b }`?** The value from `b`.

## Solved exercise

Create an updated profile without mutating the original:

~~~js
const profile = { name: "Sol", active: false };
const activeProfile = { ...profile, active: true };
console.log(profile.active, activeProfile.active);
~~~

The outputs are `false` and `true`.

## Solved coding challenge

Merge defaults and user preferences, letting the user's theme win:

~~~js
const defaults = { theme: "light", density: "comfortable" };
const preferences = { theme: "dark" };
const finalSettings = { ...defaults, ...preferences };
console.log(finalSettings);
~~~

The result is `{ theme: "dark", density: "comfortable" }`.


| [Previous: Add Controlled Access with Getters and Setters](215-add-controlled-access-with-getters-and-setters.md) | [Next: Protect Objects from Changes](217-protect-objects-from-changes.md) |
| --- | ---: |
## References

- [Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)
