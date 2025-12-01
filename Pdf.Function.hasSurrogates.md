[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / hasSurrogates

# Function: hasSurrogates()

> **hasSurrogates**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:247](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/unicode.ts#L247)

Returns `true` if the given `codePoint` is valid and must be represented
with a surrogate pair when encoded.

## Parameters

### codePoint

`number`

The code point to be evaluated.

Reference: https://en.wikipedia.org/wiki/UTF-16#Description

## Returns

`boolean`
