> [!NOTE]
> This page has been updated for jDataView 3

## Explanation

The native `DataView` setter methods (e.g. `setUint32(byteOffset, value, littleEndian)`) require `byteOffset` to be always passed in the first argument.

jDataView allows passing `undefined` as the `byteOffset` for [sequential writes](https://github.com/jDataView/jDataView/wiki/Operation-control) with the `setXXX` methods, but this can get tiresome.

To provide nicer ergonomics, jDataView provides a series of `writeXXX` methods that correspond to each of the `setXXX` methods. These `writeXXX` methods automatically set the `byteOfffset` parameter to `undefined`.

## Reference

`writeXXX(value, ...)` _(works for any `setXXX(undefined, value, ...)` method)_

### Native `DataView` types
See [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView#instance_methods) for more information.
```ts
writeFloat64(value: number, littleEndian?: boolean): void
writeFloat32(value: number, littleEndian?: boolean): void
writeBigInt64(value: bigint, littleEndian?: boolean): void
writeBigUint64(value: bigint, littleEndian?: boolean): void
writeInt32(value: number, littleEndian?: boolean): void
writeUint32(value: number, littleEndian?: boolean): void
writeInt16(value: number, littleEndian?: boolean): void
writeUint16(value: number, littleEndian?: boolean): void
writeInt8(value: number, littleEndian?: boolean): void
writeUint8(value: number, littleEndian?: boolean): void
writeInt64(value: number, littleEndian?: boolean): void
writeUint64(value: number, littleEndian?: boolean): void
```

### jDataView's extra types
See the [Strings and Blobs](https://github.com/jDataView/jDataView/wiki/Strings-and-Blobs) and [Arbitrary‐size integers](https://github.com/jDataView/jDataView/wiki/Arbitrary%E2%80%90size-integers) pages for more information.
```ts
writeBytes(value: ArrayLike<number>): void
writeString(subString: string, encoding?: string): void
writeChar(character: string): void
writeSigned(value: number, bitLength: number): void
writeUnsigned(value: number, bitLength: number): void
```
