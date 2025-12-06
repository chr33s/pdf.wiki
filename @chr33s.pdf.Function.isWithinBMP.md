[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / isWithinBMP

# Function: isWithinBMP()

> **isWithinBMP**(`codePoint`): `boolean`

Defined in: [packages/pdf/src/utils/unicode.ts:238](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/pdf/src/utils/unicode.ts#L238)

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
