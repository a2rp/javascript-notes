| [Previous: Call Functions in Different Contexts](042-call-functions-in-different-contexts.md) | [Next: Return Values from JavaScript Functions](044-return-values-from-javascript-functions.md) |
| --- | ---: |

# 043 - Pass Data to JavaScript Functions

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 042. You should know how to declare and call a function.  
**Core idea:** Parameters are named inputs that let one function handle different values.

## Add a parameter

Write a parameter name inside the function declaration's parentheses:

~~~js
function greet(name) {
    console.log("Hello, " + name);
}

greet("Ari");
greet("Sam");
~~~

The function can now greet different people without repeating its body.

## Use multiple parameters

Separate parameters with commas. Values are assigned by position:

~~~js
function describeBook(title, author) {
    console.log(title + " was written by " + author);
}

describeBook("Small Worlds", "Tara Lee");
~~~

The first argument becomes title, and the second becomes author.

Order matters:

~~~js
function subtract(first, second) {
    return first - second;
}

console.log(subtract(10, 3));
console.log(subtract(3, 10));
~~~

## Use parameters in calculations

Parameters can be used anywhere inside the function body:

~~~js
function rectangleArea(width, height) {
    const area = width * height;
    return area;
}

console.log(rectangleArea(8, 5));
~~~

Choose parameter names that explain what each value represents.

## Provide a default value

A default value is used when an argument is omitted or explicitly undefined:

~~~js
function createGreeting(name = "friend") {
    return "Hello, " + name + "!";
}

console.log(createGreeting("Lea"));
console.log(createGreeting());
console.log(createGreeting(undefined));
~~~

An explicit null is different from undefined, so it does not trigger the default:

~~~js
function label(value = "unknown") {
    return "[" + value + "]";
}

console.log(label(null));
~~~

The result is "[null]".

## Combine required and default parameters

Place required inputs before optional parameters with defaults:

~~~js
function makeBadge(name, role = "learner") {
    return name + " - " + role;
}

console.log(makeBadge("Nia", "developer"));
console.log(makeBadge("Omar"));
~~~

Defaults can use earlier parameters:

~~~js
function repeatLabel(label, count = label.length) {
    return label.repeat(count);
}

console.log(repeatLabel("go"));
console.log(repeatLabel("ha", 3));
~~~

## Handle a missing argument

Without a default, an omitted argument becomes undefined:

~~~js
function showPair(first, second) {
    console.log(first);
    console.log(second);
}

showPair("left");
~~~

If a parameter is required, check it and handle the missing case:

~~~js
function divide(total, parts) {
    if (parts === undefined || parts === 0) {
        return null;
    }

    return total / parts;
}

console.log(divide(12, 3));
console.log(divide(12));
~~~

Input validation should match the function's purpose. Here null represents an invalid or unavailable result.

## JavaScript does not declare parameter types

JavaScript function definitions do not require parameter types and do not automatically check argument types:

~~~js
function add(first, second) {
    return first + second;
}

console.log(add(2, 3));
console.log(add("2", 3));
~~~

The first call adds numbers. The second joins a string and a number. If the function requires numbers, validate or convert inputs deliberately.

~~~js
function addNumbers(first, second) {
    if (typeof first !== "number" || typeof second !== "number") {
        return null;
    }

    return first + second;
}

console.log(addNumbers(2, 3));
console.log(addNumbers("2", 3));
~~~

## Common mistakes

- Reversing arguments when parameter order matters.
- Forgetting that missing parameters become undefined.
- Expecting a default to apply when the value is null.
- Assuming JavaScript checks parameter types automatically.
- Putting optional defaults before required parameters and making calls confusing.
- Using vague parameter names such as x and y when meaningful names are clearer.

## Exercises with solutions

### Exercise 1 - Use one parameter

Write a function that accepts a city and returns a sentence about it.

~~~js
function cityMessage(city) {
    return("I am learning in " + city + ".");
}

console.log(cityMessage("Jaipur"));
~~~

### Exercise 2 - Use two ordered parameters

Write a function that accepts a first and last name and combines them.

~~~js
function fullName(firstName, lastName) {
    return firstName + " " + lastName;
}

console.log(fullName("Maya", "Das"));
~~~

### Exercise 3 - Add a default

Create a function with a default greeting of "Hi".

~~~js
function say(greeting = "Hi") {
    return greeting + " there";
}

console.log(say());
console.log(say("Welcome"));
~~~

## Coding challenges with solutions

### Challenge 1 - Calculate a delivery estimate

Accept a distance and a speed. Use a default speed of 30 and return the time in hours.

~~~js
function estimateHours(distance, speed = 30) {
    if (speed <= 0) {
        return null;
    }

    return distance / speed;
}

console.log(estimateHours(90));
console.log(estimateHours(90, 45));
~~~

### Challenge 2 - Create a formatted contact

Accept a name and an optional label defaulting to "Contact".

~~~js
function formatContact(name, label = "Contact") {
    return label + ": " + name;
}

console.log(formatContact("Aman"));
console.log(formatContact("Riya", "Mentor"));
~~~

### Challenge 3 - Validate a rating input

Accept a numeric rating and return whether it is between 1 and 5 inclusive.

~~~js
function isValidRating(rating) {
    return (
        typeof rating === "number" &&
        Number.isFinite(rating) &&
        rating >= 1 &&
        rating <= 5
    );
}

console.log(isValidRating(4));
console.log(isValidRating("4"));
console.log(isValidRating(7));
~~~

## Review

- Parameters are the named inputs in a function definition.
- Arguments provide values to those parameters when a function is called.
- Arguments are assigned to parameters in order.
- Defaults apply when an argument is omitted or undefined.
- JavaScript does not automatically enforce parameter types.

| [Previous: Call Functions in Different Contexts](042-call-functions-in-different-contexts.md) | [Next: Return Values from JavaScript Functions](044-return-values-from-javascript-functions.md) |
| --- | ---: |
## References

- [Function parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions#function_parameters)
