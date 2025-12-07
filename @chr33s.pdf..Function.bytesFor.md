[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / bytesFor

# Function: bytesFor()

> **bytesFor**(`n`): `Uint8Array`\<`ArrayBuffer`\>

Defined in: [packages/pdf/src/utils/numbers.ts:47](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/utils/numbers.ts#L47)

Converts a number into its constituent bytes and returns them as
a number[].

Returns most significant byte as first element in array. It may be necessary
to call .reverse() to get the bits in the desired order.

Example:
  bytesFor(0x02A41E) => [ 0b10, 0b10100100, 0b11110 ]

Credit for algorithm: https://stackoverflow.com/a/1936865

## Parameters

### n

`number`

## Returns

`Uint8Array`\<`ArrayBuffer`\>
