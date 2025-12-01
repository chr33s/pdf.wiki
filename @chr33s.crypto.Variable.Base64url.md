[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / Base64url

# Variable: Base64url

> `const` **Base64url**: [`Encoder`](../wiki/@chr33s.crypto.Interface.Encoder) & `object`

Defined in: [enc-base64url.ts:28](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/enc-base64url.ts#L28)

Base64url encoding strategy with URL-safe characters.

## Type Declaration

### \_map

> **\_map**: `string`

### \_reverseMap?

> `optional` **\_reverseMap**: `number`[]

### \_safe\_map

> **\_safe\_map**: `string`

### parse()

> **parse**(`base64Str`, `urlSafe?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Parameters

##### base64Str

`string`

##### urlSafe?

`boolean`

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### stringify()

> **stringify**(`wordArray`, `urlSafe?`): `string`

#### Parameters

##### wordArray

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### urlSafe?

`boolean`

#### Returns

`string`
