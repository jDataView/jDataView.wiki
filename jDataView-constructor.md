> [!NOTE]
> This page has been updated for jDataView 3

## Explanation
**jDataVIew** introduces an extra `littleEndian` argument to the constructor, which is used as the default mode of all the I/O operations if their `littleEndian` value is not passed explicitly.

## Reference
```ts
new jDataView(
    buffer: string | number | ArrayBuffer | ArrayLike<number>,
    offset?: number,
    length?: number,
    littleEndian = false
)
```