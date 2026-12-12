| [Previous: Store Numeric Data in Typed Arrays](245-store-numeric-data-in-typed-arrays.md) | [Next: Look Up Typed Array Types](247-look-up-typed-array-types.md) |
| --- | ---: |

# 246 - Use Typed Array Methods

**Course section:** Binary data and typed arrays  
**Prerequisites:** Chapter 245 and array methods.  
**Core idea:** Typed arrays provide familiar iteration and transformation methods while keeping elements in a fixed numeric format.

## Read and update elements

~~~js
const scores = new Uint8Array([72, 85, 91]);
scores[0] += 5;
scores.forEach((score, index) => console.log(index, score));
~~~

Common methods include `at`, `includes`, `indexOf`, `forEach`, `map`, `filter`, `reduce`, `slice`, `subarray`, `set`, and `sort`.

## Create a typed result

~~~js
const values = new Int16Array([2, 4, 6]);
const doubled = values.map((value) => value * 2);
console.log(doubled instanceof Int16Array);
console.log([...doubled]);
~~~

The result of `map` remains a typed array of the same kind. Values are converted to the output type's representable format.

## Copy values into a view

~~~js
const source = new Uint8Array([9, 8, 7]);
const destination = new Uint8Array(5);
destination.set(source, 1);
console.log([...destination]);
~~~

`set` copies values into an existing view at an optional offset. `subarray(start, end)` makes a view over the same underlying bytes, while `slice` makes a copy.

## Solved review

1. **Does `subarray` copy bytes?** No, it creates another view over the same buffer region.
2. **Which method copies values into an existing typed array?** `set`.
3. **What type does typed-array `map` return?** A typed array of the same constructor type.

## Solved exercise

Count how many readings are at least 10:

~~~js
const readings = new Uint8Array([4, 10, 12, 8, 15]);
const count = readings.filter((reading) => reading >= 10).length;
console.log(count);
~~~

The count is `3`.

## Solved coding challenge

Copy a range of bytes and show that a subarray shares storage:

~~~js
const bytes = new Uint8Array([1, 2, 3, 4]);
const view = bytes.subarray(1, 3);
view[0] = 20;
const copy = bytes.slice(1, 3);
console.log([...bytes], [...copy]);
~~~

The original becomes `[1, 20, 3, 4]`, while the independent copy is `[20, 3]`.

| [Previous: Store Numeric Data in Typed Arrays](245-store-numeric-data-in-typed-arrays.md) | [Next: Look Up Typed Array Types](247-look-up-typed-array-types.md) |
| --- | ---: |
## References

- [TypedArray methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)
