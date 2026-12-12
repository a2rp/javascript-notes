| [Previous: Review the Metaprogramming Reference](244-review-the-metaprogramming-reference.md) | [Next: Use Typed Array Methods](246-use-typed-array-methods.md) |
| --- | ---: |

# 245 - Store Numeric Data in Typed Arrays

**Course section:** Binary data and typed arrays  
**Prerequisites:** Arrays, numbers, and basic loops.  
**Core idea:** Typed arrays provide fixed-length, indexed views that read and write numbers using a chosen binary representation.

## Choose a numeric type

~~~js
const temperatures = new Float32Array([18.5, 20, 21.25]);
console.log(temperatures.length);
console.log(temperatures[1]);
~~~

Typed arrays include signed and unsigned integer types, clamped 8-bit values, and 32-bit or 64-bit floating point values. Each element occupies a fixed number of bytes.

~~~js
const bytes = new Uint8Array(4);
bytes[0] = 255;
bytes[1] = 300;
console.log(bytes[0], bytes[1]);
~~~

`Uint8Array` stores values from 0 through 255. Assigning 300 wraps into the representable 8-bit range, so validate application values when wrapping would be surprising.

## Create from values or a buffer

~~~js
const samples = new Int16Array([100, -20, 40]);
const buffer = new ArrayBuffer(8);
const view = new Uint16Array(buffer);
view[0] = 500;
console.log(view.byteLength, view.BYTES_PER_ELEMENT);
~~~

The buffer stores bytes. A typed array view interprets a region of that buffer as elements of one type. Views over the same buffer can see each other's updates.

## Solved review

1. **What does a typed array specify?** How bytes should be interpreted as fixed-width numeric elements.
2. **Can a typed array grow like a normal array?** No, its element length is fixed.
3. **What does `BYTES_PER_ELEMENT` report?** The number of bytes used by each element of that typed array type.

## Solved exercise

Store three pixel channel values in an unsigned byte view:

~~~js
const rgb = new Uint8Array([240, 120, 30]);
console.log([...rgb]);
~~~

The values represent red, green, and blue channels.

## Solved coding challenge

Find the average of sensor readings in a typed array:

~~~js
const readings = new Float32Array([4, 6, 8, 10]);
const total = readings.reduce((sum, reading) => sum + reading, 0);
console.log(total / readings.length);
~~~

The average is `7`.

| [Previous: Review the Metaprogramming Reference](244-review-the-metaprogramming-reference.md) | [Next: Use Typed Array Methods](246-use-typed-array-methods.md) |
| --- | ---: |
## References

- [Typed arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Typed_arrays)
