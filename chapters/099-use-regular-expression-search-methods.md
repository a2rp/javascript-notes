# Chapter 099 - Use Regular Expression Search Methods

| Previous | Next |
| --- | --- |
| [Create Regular Expression Objects](098-create-regular-expression-objects.md) | [Understand JavaScript Data Types](100-understand-javascript-data-types.md) |

Regular expressions work with both RegExp methods and String methods. Choose the method based on whether you need a yes-or-no answer, match details, or transformed text.

## test and exec

~~~js
const pattern = /\d+/;
console.log(pattern.test("order 42")); // true

const match = pattern.exec("order 42");
console.log(match[0]); // 42
console.log(match.index); // 6
~~~

test returns a boolean. exec returns match details or null.

## String match and matchAll

~~~js
console.log("a1 b2".match(/\d/)); // first match details
console.log("a1 b2".match(/\d/g)); // ["1", "2"]
~~~

Use matchAll with a global expression when capture groups and indexes are needed for every occurrence:

~~~js
const matches = [..."x=3 y=8".matchAll(/(\w)=(\d)/g)];
console.log(matches.map((item) => item[2])); // ["3", "8"]
~~~

## Replace text

~~~js
console.log("red red".replace(/red/g, "blue")); // blue blue
console.log("2025/09/18".replaceAll("/", "-")); // 2025-09-18
~~~

Use a callback when each replacement depends on captured text:

~~~js
const result = "score: 7".replace(/(\d+)/, (match, number) => String(Number(number) + 1));
console.log(result); // score: 8
~~~

## Search and split

~~~js
console.log("room 12".search(/\d/)); // 5
console.log("one, two; three".split(/[,;]\s*/)); // ["one", "two", "three"]
~~~

## Exercises with solutions

### Exercise 1

Return all letter groups.

~~~js
console.log("ab 123 cd".match(/[a-z]+/g)); // ["ab", "cd"]
~~~

### Exercise 2

Replace every digit with a hash.

~~~js
console.log("A1 B2".replace(/\d/g, "#")); // A# B#
~~~

## Coding challenge - Extract key-value pairs

Read each lowercase key and numeric value from a short line:

~~~js
const source = "apples=4 pears=7";
const pairs = [...source.matchAll(/([a-z]+)=(\d+)/g)];
const result = pairs.map((match) => [match[1], Number(match[2])]);
console.log(result); // [["apples", 4], ["pears", 7]]
~~~

## Key takeaways

- test checks whether a pattern matches; exec returns the match details.
- matchAll collects repeated matches with capture groups.
- replace and replaceAll transform text.
- search returns an index, and split can divide text using a pattern.

| Previous | Next |
| --- | --- |
| [Create Regular Expression Objects](098-create-regular-expression-objects.md) | [Understand JavaScript Data Types](100-understand-javascript-data-types.md) |
## References

- [String methods that work with regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions#using_regular_expressions_in_javascript)
