| [Previous: Use Typed Array Methods](246-use-typed-array-methods.md) | [Next: Share Bytes with an ArrayBuffer](248-share-bytes-with-an-arraybuffer.md) |
| --- | ---: |

# 247 - Look Up Typed Array Types

**Course section:** Binary data and typed arrays  
**Prerequisites:** Chapters 245 and 246.  
**Core idea:** Choose a typed array by the numeric range, signedness, and precision needed for each element.

## Integer and floating point types

| Type | Element size | Typical use |
| --- | ---: | --- |
| `Int8Array`, `Uint8Array` | 1 byte | Small signed or unsigned integers |
| `Uint8ClampedArray` | 1 byte | Image channel values clamped from 0 to 255 |
| `Int16Array`, `Uint16Array` | 2 bytes | Wider integer samples |
| `Int32Array`, `Uint32Array` | 4 bytes | 32-bit integer values |
| `Float32Array` | 4 bytes | Compact approximate decimal values |
| `Float64Array` | 8 bytes | Higher precision decimal values |

`BigInt64Array` and `BigUint64Array` store 64-bit integers as BigInt values.

## Clamped versus wrapping values

~~~js
const wrapped = new Uint8Array([260, -2]);
const clamped = new Uint8ClampedArray([260, -2]);

console.log([...wrapped]);
console.log([...clamped]);
~~~

The unsigned byte type wraps values into its 8-bit range. The clamped type limits values to 0 through 255, which is useful for pixel channels.

## Check an element size

~~~js
console.log(Int16Array.BYTES_PER_ELEMENT);
console.log(Float64Array.BYTES_PER_ELEMENT);
~~~

The values are `2` and `8` bytes. The constructor also accepts a length, an iterable, or a compatible buffer and offset.

## Solved review

1. **Which type clamps channel values to 0 through 255?** `Uint8ClampedArray`.
2. **Which type is useful for approximate decimal measurements with less storage than Float64?** `Float32Array`.
3. **Are all typed arrays signed?** No. Types beginning with `Uint` are unsigned.

## Solved exercise

Choose an appropriate view for four pixel channel values:

~~~js
const pixel = new Uint8ClampedArray([30, 120, 220, 255]);
console.log(pixel.BYTES_PER_ELEMENT, pixel.length);
~~~

Each value occupies one byte and the view has four elements.

## Solved coding challenge

Store whole-number inventory counts and sum them:

~~~js
const stock = new Uint16Array([120, 45, 300]);
const total = stock.reduce((sum, count) => sum + count, 0);
console.log(total, stock.byteLength);
~~~

The total is `465`; the three 16-bit elements use six bytes.

| [Previous: Use Typed Array Methods](246-use-typed-array-methods.md) | [Next: Share Bytes with an ArrayBuffer](248-share-bytes-with-an-arraybuffer.md) |
| --- | ---: |
## References

- [TypedArray reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)
