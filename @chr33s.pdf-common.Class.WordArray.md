[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-common](../wiki/@chr33s.pdf-common) / WordArray

# Class: WordArray

Defined in: [crypto/word-array.ts:8](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L8)

## Constructors

### Constructor

> **new WordArray**(`words?`, `sigBytes?`): `WordArray`

Defined in: [crypto/word-array.ts:12](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L12)

#### Parameters

##### words?

`number`[]

##### sigBytes?

`number`

#### Returns

`WordArray`

## Properties

### sigBytes

> **sigBytes**: `number`

Defined in: [crypto/word-array.ts:10](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L10)

***

### words

> **words**: `number`[]

Defined in: [crypto/word-array.ts:9](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L9)

## Methods

### clamp()

> **clamp**(): `void`

Defined in: [crypto/word-array.ts:83](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L83)

#### Returns

`void`

***

### clone()

> **clone**(): `WordArray`

Defined in: [crypto/word-array.ts:91](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L91)

#### Returns

`WordArray`

***

### concat()

> **concat**(`wordArray`): `WordArray`

Defined in: [crypto/word-array.ts:60](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L60)

#### Parameters

##### wordArray

`WordArray`

#### Returns

`WordArray`

***

### toString()

> **toString**(`encoder?`): `string`

Defined in: [crypto/word-array.ts:56](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L56)

#### Parameters

##### encoder?

`Encoder`

#### Returns

`string`

***

### toUint8Array()

> **toUint8Array**(): `Uint8Array`

Defined in: [crypto/word-array.ts:48](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L48)

Convert WordArray to Uint8Array

#### Returns

`Uint8Array`

***

### create()

> `static` **create**(`words?`, `sigBytes?`): `WordArray`

Defined in: [crypto/word-array.ts:17](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L17)

#### Parameters

##### words?

`number`[]

##### sigBytes?

`number`

#### Returns

`WordArray`

***

### fromUint8Array()

> `static` **fromUint8Array**(`bytes`): `WordArray`

Defined in: [crypto/word-array.ts:32](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L32)

Create WordArray from Uint8Array

#### Parameters

##### bytes

`Uint8Array`

#### Returns

`WordArray`

***

### random()

> `static` **random**(`nBytes`): `WordArray`

Defined in: [crypto/word-array.ts:24](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/common/src/crypto/word-array.ts#L24)

Creates a word array filled with random bytes.

#### Parameters

##### nBytes

`number`

#### Returns

`WordArray`
