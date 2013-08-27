jDataView has addition of Char, String and Bytes utilities.
String operations globally support 'binary' (by default) and 'utf8' encodings; Char is always one-byte 'binary'.

* `getChar(byteOffset)`
* `setChar(byteOffset, char)`
* `writeChar(char)`
* `getString(byteLength, byteOffset, encoding = 'binary')`
* `setString(byteOffset, chars, encoding = 'binary')`
* `writeString(chars, encoding = 'binary')`
* `getBytes(length, byteOffset, littleEndian = true, toArray = false)`
* `setBytes(byteOffset, bytes, littleEndian = true)`
* `writeBytes(bytes, littleEndian = true)`