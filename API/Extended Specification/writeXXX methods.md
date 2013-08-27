Also, specification DataView setters require `byteOffset` as first argument, and passing `undefined` for sequential writes can be not very convenient.
You can use `writeXXX` methods instead, which will set values at current position automatically:

* `writeInt8(value)`
* `writeUint8(value)`
* `writeInt16(value, littleEndian)`
* `writeUint16(value, littleEndian)`
* `writeInt32(value, littleEndian)`
* `writeUint32(value, littleEndian)`
* `writeFloat32(value, littleEndian)`
* `writeFloat64(value, littleEndian)`