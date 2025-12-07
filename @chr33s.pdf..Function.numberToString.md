[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / numberToString

# Function: numberToString()

> **numberToString**(`num`): `string`

Defined in: [packages/pdf/src/utils/numbers.ts:9](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/numbers.ts#L9)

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
