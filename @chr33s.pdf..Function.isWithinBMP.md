[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / isWithinBMP

# Function: isWithinBMP()

> **isWithinBMP**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:233](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/utils/unicode.ts#L233)

Returns `true` if the `codePoint` is within the
Basic Multilingual Plane (BMP). Code points inside the BMP are not encoded
with surrogate pairs.

Reference: https://en.wikipedia.org/wiki/UTF-16#Description

## Parameters

### codePoint

`number`

## Returns

`boolean`
