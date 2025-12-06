[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / isWithinBMP

# Function: isWithinBMP()

> **isWithinBMP**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:238](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/utils/unicode.ts#L238)

Returns `true` if the `codePoint` is within the
Basic Multilingual Plane (BMP). Code points inside the BMP are not encoded
with surrogate pairs.

## Parameters

### codePoint

`number`

The code point to be evaluated.

Reference: https://en.wikipedia.org/wiki/UTF-16#Description

## Returns

`boolean`
