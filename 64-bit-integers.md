> [!NOTE]
> This page has been updated for jDataView 3

## `BigInt`s
Because jDataView extends JavaScript's built-in `DataView` class, the [`setBigInt64`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView/setBigInt64), [`setBigUint64`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView/setBigUint64), [`getBigInt64`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView/getBigInt64), and [`getBigUint64`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView/getBigUint64) methods work as you would expect.

Of course, jDataView also has corresponding [`writeXXX`](https://github.com/jDataView/jDataView/wiki/writeXXX-methods) versions: `writeBigInt64`, and `writeBigUint64`.

## Regular `Number`s

> [!WARNING]
> For values larger than [`Number.MAX_SAFE_INTEGER`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER), consider using the `BigInt` methods above.

jDataView was around before `BigInt`s existed! At the time, there was no option but to implement Int64 methods in a bespoke way.

Now, these methods are kept as helpful utilities. Be careful though, because they'll just return regular numbers, so you will lose precision when reading very large numbers.

* `getInt64(byteOffset, littleEndian)`
* `setInt64(byteOffset, value, littleEndian)`
* `writeInt64(value, littleEndian)`
* `getUint64(byteOffset, littleEndian)`
* `setUint64(byteOffset, value, littleEndian)`
* `writeUint64(value, littleEndian)`