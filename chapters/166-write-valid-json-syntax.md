# Chapter 166 - Write Valid JSON Syntax

| Previous | Next |
| --- | --- |
| [Understand JSON Data](165-understand-json-data.md) | [Choose Valid JSON Value Types](167-choose-valid-json-value-types.md) |

JSON resembles JavaScript object syntax but follows stricter rules. JSON objects use braces and arrays use brackets. Property names and strings must use double quotes.

## Valid object and array

~~~json
{
    "title": "Morning walk",
    "minutes": 25,
    "tags": ["outside", "health"],
    "completed": false
}
~~~

## Rules to remember

- Put double quotes around each property name.
- Use double quotes for string values.
- Separate properties or items with commas.
- Do not put a trailing comma after the final item.
- Do not add comments or JavaScript expressions.
- Use `true`, `false`, and `null` in lowercase.

This is valid JavaScript but invalid JSON:

~~~js
const settings = { theme: 'dark', }; // JavaScript object syntax
~~~

The equivalent JSON is:

~~~json
{ "theme": "dark" }
~~~

Whitespace and line breaks outside strings do not affect JSON meaning. A parser reports malformed text with a `SyntaxError`.

~~~js
try {
    const value = JSON.parse('{"theme":"dark"}');
    console.log(value.theme);
} catch (error) {
    console.error("The JSON text is invalid.");
}
~~~

## Exercises with answers

1. **Are single-quoted JSON strings allowed?** No, JSON strings require double quotes.
2. **Can JSON contain a comment?** No.
3. **Is `{"score": 5,}` valid?** No, remove the trailing comma.

### Coding challenge with solution

Correct this invalid JSON: `{name: 'Ari', "scores": [8, 9,],}`.

~~~json
{
    "name": "Ari",
    "scores": [8, 9]
}
~~~

| Previous | Next |
| --- | --- |
| [Understand JSON Data](165-understand-json-data.md) | [Choose Valid JSON Value Types](167-choose-valid-json-value-types.md) |
## References

- [JSON syntax](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON)
