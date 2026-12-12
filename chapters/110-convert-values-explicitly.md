# Chapter 110 - Convert Values Explicitly

| Previous | Next |
| --- | --- |
| [Understand JavaScript Type Coercion](109-understand-javascript-type-coercion.md) | [Unpack Values with Destructuring](111-unpack-values-with-destructuring.md) |

Explicit conversion makes it clear that a value changes type. It is especially useful when handling form input, API data, and display text.

## Convert to strings

~~~js
console.log(String(42)); // "42"
console.log(String(false)); // "false"
console.log(String(null)); // "null"
~~~

Template strings also convert inserted values to text:

~~~js
const total = 18;
console.log(`Total: ${total}`); // "Total: 18"
~~~

## Convert to numbers

~~~js
console.log(Number("42")); // 42
console.log(Number("3.5")); // 3.5
console.log(Number("hello")); // NaN
~~~

`Number()` converts the complete input. `parseInt()` and `parseFloat()` read a numeric prefix and can be useful when that behavior is intended.

~~~js
console.log(parseInt("24px", 10)); // 24
console.log(parseFloat("3.75rem")); // 3.75
~~~

Always validate the result when input may be invalid. Also remember that `Number("")` and `Number(null)` both produce zero.

## Convert to booleans

~~~js
console.log(Boolean(1)); // true
console.log(Boolean(0)); // false
console.log(Boolean("hello")); // true
console.log(Boolean("")); // false
~~~

Boolean conversion follows the truthy and falsy rules from the previous chapter. It does not check whether text says `"true"`.

~~~js
console.log(Boolean("false")); // true, because it is a non-empty string
~~~

## Convert carefully

Do not convert formatted currency strings by simply removing punctuation unless the input format is known. Keep data in a predictable type and validate at the boundary where it enters your program.

## Exercises

1. What does `Number("hello")` return?
2. Why does `Boolean("false")` return true?
3. When might `parseFloat()` be more useful than `Number()`?

### Coding challenge

Convert a form value to a number and return a clear message if it is not numeric.

~~~js
function readQuantity(rawValue) {
    const quantity = Number(rawValue);
    if (rawValue.trim() === "" || Number.isNaN(quantity)) {
        return "Enter a quantity using digits";
    }
    return quantity;
}

console.log(readQuantity("12")); // 12
console.log(readQuantity("many")); // message
~~~

The empty string is checked separately because converting it with `Number()` would return zero.

| Previous | Next |
| --- | --- |
| [Understand JavaScript Type Coercion](109-understand-javascript-type-coercion.md) | [Unpack Values with Destructuring](111-unpack-values-with-destructuring.md) |
## References

- [Type conversions](https://developer.mozilla.org/en-US/docs/Glossary/Type_Conversion)
