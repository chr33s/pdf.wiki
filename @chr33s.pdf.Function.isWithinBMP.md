[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / isWithinBMP

# Function: isWithinBMP()

> **isWithinBMP**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:238](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/pdf/src/utils/unicode.ts#L238)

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
