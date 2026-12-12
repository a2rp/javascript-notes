| [Previous: Look Up Typed Array Types](247-look-up-typed-array-types.md) | [Next: Read Binary Values with DataView](249-read-binary-values-with-dataview.md) |
| --- | ---: |

# 248 - Share Bytes with an ArrayBuffer

**Course section:** Binary data and typed arrays  
**Prerequisites:** Chapters 245 to 247.  
**Core idea:** An `ArrayBuffer` is a fixed-length region of bytes; typed arrays and `DataView` provide ways to interpret those bytes.

## Allocate a buffer

~~~js
const buffer = new ArrayBuffer(8);
console.log(buffer.byteLength);
~~~

An `ArrayBuffer` does not expose indexed values directly. Create a view to read or write its contents.

## Make multiple views

~~~js
const buffer = new ArrayBuffer(8);
const bytes = new Uint8Array(buffer);
const words = new Uint16Array(buffer);

bytes[0] = 1;
bytes[1] = 2;
console.log(words[0]);
~~~

Both views refer to the same bytes. The numeric value observed through `words` depends on the platform's byte order. Use `DataView` when byte order must be specified explicitly.

## Copy a buffer

~~~js
const original = new Uint8Array([5, 10, 15]).buffer;
const duplicate = original.slice(0);
console.log(duplicate.byteLength);
~~~

The copied buffer has its own bytes. An `ArrayBuffer` has a fixed size, though a resizable buffer can be created explicitly where supported.

## Solved review

1. **Can an ArrayBuffer be indexed like an array?** No, use a view such as `Uint8Array` or `DataView`.
2. **Do two views over one buffer share bytes?** Yes.
3. **How many bytes are in `new ArrayBuffer(12)`?** Twelve.

## Solved exercise

Write and read three byte values:

~~~js
const buffer = new ArrayBuffer(3);
const view = new Uint8Array(buffer);
view.set([11, 22, 33]);
console.log([...view]);
~~~

The view contains `[11, 22, 33]`.

## Solved coding challenge

Create a buffer for eight unsigned 16-bit values and report its size:

~~~js
const count = 8;
const buffer = new ArrayBuffer(count * Uint16Array.BYTES_PER_ELEMENT);
const values = new Uint16Array(buffer);
console.log(values.length, buffer.byteLength);
~~~

The view has eight elements and the buffer uses sixteen bytes.

| [Previous: Look Up Typed Array Types](247-look-up-typed-array-types.md) | [Next: Read Binary Values with DataView](249-read-binary-values-with-dataview.md) |
| --- | ---: |
## References

- [ArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer)
