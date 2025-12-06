[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / utf16Decode

# Function: utf16Decode()

> **utf16Decode**(`input`, `byteOrderMark`): `string`

Defined in: [packages/pdf/src/utils/unicode.ts:279](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/utils/unicode.ts#L279)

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
