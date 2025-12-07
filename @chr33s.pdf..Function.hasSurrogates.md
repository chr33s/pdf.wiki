[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / hasSurrogates

# Function: hasSurrogates()

> **hasSurrogates**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:241](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/unicode.ts#L241)

Returns `true` if the given `codePoint` is valid and must be represented
with a surrogate pair when encoded.

Reference: https://en.wikipedia.org/wiki/UTF-16#Description

## Parameters

### codePoint

`number`

## Returns

`boolean`
