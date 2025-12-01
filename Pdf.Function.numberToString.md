[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / numberToString

# Function: numberToString()

> **numberToString**(`num`): `string`

Defined in: [packages/pdf/src/utils/numbers.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/numbers.ts#L9)

Converts a number to its string representation in decimal. This function
differs from simply converting a number to a string with `.toString()`
because this function's output string will **not** contain exponential
notation.

Credit: https://stackoverflow.com/a/46545519

## Parameters

### num

`number`

## Returns

`string`
