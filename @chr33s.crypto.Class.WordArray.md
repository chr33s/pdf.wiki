[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / WordArray

# Class: WordArray

Defined in: [core.ts:44](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L44)

An array of 32-bit words.

## Constructors

### Constructor

> **new WordArray**(`words?`, `sigBytes?`): `WordArray`

Defined in: [core.ts:54](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L54)

Initializes a newly created word array.

#### Parameters

##### words?

`number`[]

An array of 32-bit words.

##### sigBytes?

`number`

The number of significant bytes in the words.

#### Returns

`WordArray`

## Properties

### sigBytes

> **sigBytes**: `number`

Defined in: [core.ts:46](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L46)

***

### words

> **words**: `number`[]

Defined in: [core.ts:45](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L45)

## Methods

### clamp()

> **clamp**(): `void`

Defined in: [core.ts:112](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L112)

Removes insignificant bits.

#### Returns

`void`

***

### clone()

> **clone**(): `WordArray`

Defined in: [core.ts:125](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L125)

Creates a copy of this word array.

#### Returns

`WordArray`

The clone.

***

### concat()

> **concat**(`wordArray`): `WordArray`

Defined in: [core.ts:82](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L82)

Concatenates a word array to this word array.

#### Parameters

##### wordArray

`WordArray`

The word array to append.

#### Returns

`WordArray`

This word array.

***

### toString()

> **toString**(`encoder?`): `string`

Defined in: [core.ts:72](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L72)

Converts this word array to a string.

#### Parameters

##### encoder?

[`Encoder`](../wiki/@chr33s.crypto.Interface.Encoder)

The encoding strategy to use. Default: Hex

#### Returns

`string`

The stringified word array.

***

### create()

> `static` **create**(`words?`, `sigBytes?`): `WordArray`

Defined in: [core.ts:62](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L62)

Creates a new WordArray instance

#### Parameters

##### words?

`number`[]

##### sigBytes?

`number`

#### Returns

`WordArray`

***

### random()

> `static` **random**(`nBytes`): `WordArray`

Defined in: [core.ts:136](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/core.ts#L136)

Creates a word array filled with random bytes.

#### Parameters

##### nBytes

`number`

The number of random bytes to generate.

#### Returns

`WordArray`

The random word array.
