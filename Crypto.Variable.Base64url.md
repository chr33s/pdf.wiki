[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / Base64url

# Variable: Base64url

> `const` **Base64url**: [`Encoder`](../wiki/Crypto.Interface.Encoder) & `object`

Defined in: [enc-base64url.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/enc-base64url.ts#L28)

Base64url encoding strategy with URL-safe characters.

## Type Declaration

### \_map

> **\_map**: `string`

### \_reverseMap?

> `optional` **\_reverseMap**: `number`[]

### \_safe\_map

> **\_safe\_map**: `string`

### parse()

> **parse**(`base64Str`, `urlSafe?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Parameters

##### base64Str

`string`

##### urlSafe?

`boolean`

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### stringify()

> **stringify**(`wordArray`, `urlSafe?`): `string`

#### Parameters

##### wordArray

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### urlSafe?

`boolean`

#### Returns

`string`
