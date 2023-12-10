> [!NOTE]
> This page has been updated for jDataView 3

## Explanation

The native `DataView` setter methods (e.g. `setUint32(byteOffset, value, littleEndian)`) require `byteOffset` to be always passed in the first argument.

jDataView allows passing `undefined` as the `byteOffset` for [sequential writes](https://github.com/jDataView/jDataView/wiki/Operation-control) with the `setXXX` methods, but this can get tiresome.

To provide nicer ergonomics, jDataView provides a series of `writeXXX` methods that correspond to each of the `setXXX` methods. These `writeXXX` methods automatically set the `byteOfffset` parameter to `undefined`.

## Method reference

- `writeXXX(value, ...)` _(works for any `setXXX(undefined, value, ...)` method)_

### Native DataView types
- `writeFloat64(value: number, littleEndian?: boolean)`
- `writeFloat32(value: number, littleEndian?: boolean)`
- `writeBigInt64(value: bigint, littleEndian?: boolean)`
- `writeBigUint64(value: bigint, littleEndian?: boolean)`
- `writeInt32(value: number, littleEndian?: boolean)`
- `writeUint32(value: number, littleEndian?: boolean)`
- `writeInt16(value: number, littleEndian?: boolean)`
- `writeUint16(value: number, littleEndian?: boolean)`
- `writeInt8(value: number, littleEndian?: boolean)`
- `writeUint8(value: number, littleEndian?: boolean)`
- `writeInt64(value: number, littleEndian?: boolean)`
- `writeUint64(value: number, littleEndian?: boolean)`

### jDataView types
- `writeBytes(value: ArrayLike<number>)`
- `writeString(subString: string, encoding?: string)`
- `writeChar(character: string)`
- `writeSigned(value: number, bitLength: number)`
- `writeUnsigned(value: number, bitLength: number)`
