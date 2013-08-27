Addition of a `littleEndian` argument to the constructor. Big Endian will be the default mode of getters if their `littleEndian` value is undefined.

* `jDataView(buffer, offset, length, littleEndian = false)`

The `byteOffset` parameter is now optional. If you omit it, it will read right after the latest read offset. You can interact with the internal pointer with those two functions.

* `seek(byteOffset)`
    * Moves the internal pointer to the position
* `tell()`
    * Returns the current position
* `skip(byteLength)`
    * Skips given count of bytes
* `slice(start, end, forceCopy = false)`
    * Returns view (`jDataView`) on part of original one; may point to the same memory buffer or copy data into new one depending on `forceCopy` parameter.