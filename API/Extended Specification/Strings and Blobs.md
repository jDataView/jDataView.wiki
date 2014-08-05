jDataView has support for additional Char, String and Bytes types.

String operations globally support 'binary' (by default) and 'utf-8' encodings; Char is always one-byte 'binary'.

In Node.js and browsers with native or [polyfilled](https://github.com/inexorabletash/text-encoding) [`TextEncoder`](https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder.encode)/[`TextDecoder`](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder.decode) support other encodings will be supported, too.

* `getChar(byteOffset)`
* `setChar(byteOffset, char)`
* `writeChar(char)`
* `getString(byteLength, byteOffset, encoding = 'binary')`
* `setString(byteOffset, chars, encoding = 'binary')`
* `writeString(chars, encoding = 'binary')`
* `getBytes(length, byteOffset, littleEndian = true, toArray = false)`
* `setBytes(byteOffset, bytes, littleEndian = true)`
* `writeBytes(bytes, littleEndian = true)`