| [Previous: Return Values from JavaScript Functions](044-return-values-from-javascript-functions.md) | [Next: Store Functions in Expressions](046-store-functions-in-expressions.md) |
| --- | ---: |

# 045 - Understand JavaScript Function Arguments

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 044. You should know parameters, default values, and return statements.  
**Core idea:** Arguments are the values supplied in a function call, and JavaScript assigns them to parameters by position.

## Parameters are names, arguments are values

~~~js
function createLabel(topic, level) {
    return topic + " - " + level;
}

const label = createLabel("Functions", "Beginner");
console.log(label);
~~~

topic and level are parameters in the definition. "Functions" and "Beginner" are arguments in the call.

## Argument order matters

Each argument is assigned to the parameter in the same position:

~~~js
function subtract(first, second) {
    return first - second;
}

console.log(subtract(12, 5));
console.log(subtract(5, 12));
~~~

The results are different because the values are assigned in a different order.

Arguments can be expressions or variables, not only literal values:

~~~js
const basePrice = 30;
const extraFee = 5;

function addFees(price, fee) {
    return price + fee;
}

console.log(addFees(basePrice, extraFee * 2));
~~~

## Missing and extra arguments

If a function receives fewer arguments than parameters, the missing parameter value is undefined unless it has a default:

~~~js
function describe(first, second = "not provided") {
    return first + " / " + second;
}

console.log(describe("ready"));
console.log(describe("ready", "approved"));
~~~

JavaScript does not automatically reject extra arguments. Named parameters do not use them unless the function reads them through rest parameters or the arguments object.

~~~js
function showFirst(first) {
    return first;
}

console.log(showFirst("A", "B", "C"));
~~~

The result is "A".

## Collect any number of arguments with rest

Put ... before the final parameter to collect remaining arguments into an array:

~~~js
function sumScores(...scores) {
    return scores.reduce((total, score) => total + score, 0);
}

console.log(sumScores(5, 7, 8));
console.log(sumScores(10, 20));
console.log(sumScores());
~~~

The rest parameter must be last:

~~~js
function logEvent(category, ...details) {
    return {
        category,
        details,
    };
}

console.log(logEvent("build", "started", "finished"));
~~~

Here category receives the first argument, and details receives an array of the rest.

## The arguments object

Traditional functions have an arguments object that contains the values passed to the call:

~~~js
function showReceivedValues() {
    console.log(arguments.length);
    console.log(arguments[0]);
}

showReceivedValues("red", "blue");
~~~

The arguments object is array-like, but it is not a normal array. In modern code, rest parameters are usually clearer and provide array methods directly.

Arrow functions do not have their own arguments object. Use a rest parameter when an arrow function needs a variable number of values:

~~~js
const listValues = (...values) => values;

console.log(listValues("one", "two", "three"));
~~~

## Arguments are passed as values

When a function receives a primitive value, changing its parameter does not change the caller's variable:

~~~js
function changeCount(count) {
    count = 99;
}

let originalCount = 3;
changeCount(originalCount);

console.log(originalCount);
~~~

Objects work differently because the value copied into the parameter refers to the same object. Mutating a property through that reference is visible to the caller:

~~~js
function renameMember(member) {
    member.name = "Updated";
}

const profile = { name: "Original" };
renameMember(profile);

console.log(profile.name);
~~~

Reassigning the parameter itself does not replace the caller's variable:

~~~js
function replaceProfile(member) {
    member = { name: "New object" };
}

const profile = { name: "Original object" };
replaceProfile(profile);

console.log(profile.name);
~~~

JavaScript passes argument values. For objects, that value is a reference to an object.

## Validate arguments when the function needs it

JavaScript does not enforce types or argument counts automatically. A function can check its own requirements:

~~~js
function calculateArea(width, height) {
    if (
        typeof width !== "number" ||
        typeof height !== "number" ||
        width < 0 ||
        height < 0
    ) {
        return null;
    }

    return width * height;
}

console.log(calculateArea(5, 4));
console.log(calculateArea("5", 4));
~~~

## Common mistakes

- Confusing the parameter names in a definition with argument values in a call.
- Supplying arguments in the wrong order.
- Assuming too few or too many arguments always cause an error.
- Treating arguments as an actual array.
- Using the arguments object inside an arrow function.
- Assuming reassigning an object parameter replaces the caller's variable.

## Exercises with solutions

### Exercise 1 - Match arguments to parameters

Call a function with a city and a country in the correct order.

~~~js
function locationLabel(city, country) {
    return city + ", " + country;
}

console.log(locationLabel("Kochi", "India"));
~~~

### Exercise 2 - Collect additional values

Write a function that returns an array of all values after its first category argument.

~~~js
function collectItems(category, ...items) {
    return { category, items };
}

console.log(collectItems("tools", "editor", "terminal"));
~~~

### Exercise 3 - Use arguments count

Use a rest parameter to report how many values were provided.

~~~js
function countInputs(...inputs) {
    return inputs.length;
}

console.log(countInputs("a", "b", "c"));
~~~

## Coding challenges with solutions

### Challenge 1 - Find the largest value

Accept any number of numeric arguments and return the largest. Return null when no values were provided.

~~~js
function largestValue(...values) {
    if (values.length === 0) {
        return null;
    }

    return Math.max(...values);
}

console.log(largestValue(8, 12, 3, 19));
console.log(largestValue());
~~~

### Challenge 2 - Create a line from any number of words

Accept a separator first, then join all remaining words with it.

~~~js
function joinWords(separator, ...words) {
    return words.join(separator);
}

console.log(joinWords(" / ", "plan", "build", "ship"));
~~~

### Challenge 3 - Protect a caller's object

Return a copied profile with an updated city, leaving the original profile unchanged.

~~~js
function withUpdatedCity(profile, city) {
    return {
        ...profile,
        city,
    };
}

const originalProfile = { name: "Asha", city: "Delhi" };
const updatedProfile = withUpdatedCity(originalProfile, "Jaipur");

console.log(originalProfile.city);
console.log(updatedProfile.city);
~~~

## Review

- Arguments provide values to parameters in positional order.
- Missing arguments become undefined unless a default is used.
- Extra arguments are ignored by named parameters unless collected.
- Rest parameters collect remaining arguments into a real array.
- JavaScript passes values, including object reference values.

| [Previous: Return Values from JavaScript Functions](044-return-values-from-javascript-functions.md) | [Next: Store Functions in Expressions](046-store-functions-in-expressions.md) |
| --- | ---: |
## References

- [The arguments object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments)
