> [!NOTE]
> This page has been updated for jDataView 3

## Explanation

jDataView supports additional `Char`, `String` and `Bytes` types.

`String` operations all support `'binary'` (by default) and `'utf-8'` encodings.
Additionally, `getString` supports all the encodings supported by TextDecoder](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder/encoding).

`Char` is always encoded as one-byte `'binary'`.

The setter methods for `Bytes` will accept any `ArrayLike<number>`, but the getter method will always return a `Uint8Array` of bytes.

## Reference

```ts
getString(byteLength: number, byteOffset: number | undefined, encoding = 'binary'): string
setString(byteOffset: number | undefined, str: string, encoding = 'binary'): void
writeString(str: string, encoding = 'binary'): void

getChar(byteOffset: number | undefined): string
setChar(byteOffset: number | undefined, char: string): void
writeChar(char: string): void

getBytes(length: number, byteOffset: number | undefined, littleEndian = true, toArray = false): Uint8Array
setBytes(byteOffset: number | undefined, bytes: ArrayLike<number>, littleEndian = true): void
writeBytes(bytes: ArrayLike<number>, littleEndian = true): void
```