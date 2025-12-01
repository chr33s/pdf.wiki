[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / utf16Decode

# Function: utf16Decode()

> **utf16Decode**(`input`, `byteOrderMark`): `string`

Defined in: [packages/pdf/src/utils/unicode.ts:279](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/unicode.ts#L279)

Decodes a Uint8Array of data to a string using UTF-16.

Note that this function attempts to recover from erronous input by
inserting the replacement character (�) to mark invalid code points
and surrogate pairs.

## Parameters

### input

`Uint8Array`

A Uint8Array containing UTF-16 encoded data

### byteOrderMark

`boolean` = `true`

Whether or not a byte order marker (BOM) should be read
                     at the start of the encoding. (default `true`)

## Returns

`string`

The decoded string.
