Addition of bitfield support. Allows to use `bitLength` <= 32 bits. Don't forget to ensure byte padding before reading non-bitfield values after calling those methods.

* `getSigned(bitLength, byteOffset)`
* `setSigned(byteOffset, value, bitLength)`
* `writeSigned(value, bitLength)`
* `getUnsigned(bitLength, byteOffset)`
* `setUnsigned(byteOffset, value, bitLength)`
* `writeUnsigned(value, bitLength)`