[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / utf16Decode

# Function: utf16Decode()

> **utf16Decode**(`input`, `byteOrderMark`): `string`

Defined in: [packages/pdf/src/utils/unicode.ts:271](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/unicode.ts#L271)

Decodes a Uint8Array of data to a string using UTF-16.

Note that this function attempts to recover from erronous input by
inserting the replacement character (�) to mark invalid code points
and surrogate pairs.

                     at the start of the encoding. (default `true`)

## Parameters

### input

`Uint8Array`

### byteOrderMark

`boolean` = `true`

## Returns

`string`

The decoded string.
