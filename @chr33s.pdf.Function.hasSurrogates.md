[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / hasSurrogates

# Function: hasSurrogates()

> **hasSurrogates**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:247](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/utils/unicode.ts#L247)

Returns `true` if the given `codePoint` is valid and must be represented
with a surrogate pair when encoded.

## Parameters

### codePoint

`number`

The code point to be evaluated.

Reference: https://en.wikipedia.org/wiki/UTF-16#Description

## Returns

`boolean`
