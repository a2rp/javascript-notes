| [Previous: Share Bytes with an ArrayBuffer](248-share-bytes-with-an-arraybuffer.md) | [Next: Coordinate Shared Data with Atomics](250-coordinate-shared-data-with-atomics.md) |
| --- | ---: |

# 249 - Read Binary Values with DataView

**Course section:** Binary data and typed arrays  
**Prerequisites:** Chapters 245 to 248.  
**Core idea:** `DataView` reads and writes several numeric formats at chosen byte offsets, with explicit byte-order control for multi-byte values.

## Write and read a value

~~~js
const buffer = new ArrayBuffer(4);
const view = new DataView(buffer);

view.setUint16(0, 513, true);
console.log(view.getUint16(0, true));
~~~

The final `true` requests little-endian byte order. For multi-byte values, passing the byte order explicitly makes the intended format clear.

## Read different formats

~~~js
const buffer = new ArrayBuffer(8);
const view = new DataView(buffer);

view.setInt8(0, -4);
view.setFloat32(4, 3.5, false);
console.log(view.getInt8(0));
console.log(view.getFloat32(4, false));
~~~

Methods include getters and setters for signed and unsigned integers and floating point values. Offsets are measured in bytes. Access outside the buffer throws a `RangeError`.

## Parse a small record

~~~js
function readHeader(buffer) {
    const view = new DataView(buffer);
    return {
        version: view.getUint8(0),
        itemCount: view.getUint16(1, true),
    };
}
~~~

Write the format specification down when designing binary data, including field offsets, widths, signedness, and endianness.

## Solved review

1. **How is `DataView` different from a typed array?** It can access several value types at arbitrary byte offsets in one buffer.
2. **What does little-endian mean?** The least significant byte is stored at the lower byte address.
3. **What happens when a getter reads past the buffer?** It throws a `RangeError`.

## Solved exercise

Store a version byte followed by a 16-bit count:

~~~js
const buffer = new ArrayBuffer(3);
const view = new DataView(buffer);
view.setUint8(0, 2);
view.setUint16(1, 500, true);
console.log(view.getUint8(0), view.getUint16(1, true));
~~~

The values read back are `2` and `500`.

## Solved coding challenge

Write and read a float and an unsigned short using a documented layout:

~~~js
const buffer = new ArrayBuffer(6);
const view = new DataView(buffer);
view.setFloat32(0, 12.5, true);
view.setUint16(4, 42, true);
console.log(view.getFloat32(0, true), view.getUint16(4, true));
~~~

The six-byte record contains the float in bytes 0 to 3 and the count in bytes 4 to 5.

| [Previous: Share Bytes with an ArrayBuffer](248-share-bytes-with-an-arraybuffer.md) | [Next: Coordinate Shared Data with Atomics](250-coordinate-shared-data-with-atomics.md) |
| --- | ---: |
## References

- [DataView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView)
