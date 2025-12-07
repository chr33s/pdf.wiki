[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / hasSurrogates

# Function: hasSurrogates()

> **hasSurrogates**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:241](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/utils/unicode.ts#L241)

Returns `true` if the given `codePoint` is valid and must be represented
with a surrogate pair when encoded.

Reference: https://en.wikipedia.org/wiki/UTF-16#Description

## Parameters

### codePoint

`number`

## Returns

`boolean`
