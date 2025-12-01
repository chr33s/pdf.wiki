[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / X64WordArray

# Class: X64WordArray

Defined in: [x64-core.ts:44](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L44)

An array of 64-bit words.

## Constructors

### Constructor

> **new X64WordArray**(`words?`, `sigBytes?`): `X64WordArray`

Defined in: [x64-core.ts:54](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L54)

Initializes a newly created word array.

#### Parameters

##### words?

[`X64Word`](../wiki/@chr33s.crypto.Class.X64Word)[]

An array of CryptoJS.x64.Word objects.

##### sigBytes?

`number`

The number of significant bytes in the words.

#### Returns

`X64WordArray`

## Properties

### sigBytes

> **sigBytes**: `number`

Defined in: [x64-core.ts:46](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L46)

***

### words

> **words**: [`X64Word`](../wiki/@chr33s.crypto.Class.X64Word)[]

Defined in: [x64-core.ts:45](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L45)

## Methods

### clone()

> **clone**(): `X64WordArray`

Defined in: [x64-core.ts:90](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L90)

Creates a copy of this word array.

#### Returns

`X64WordArray`

The clone.

***

### toX32()

> **toX32**(): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [x64-core.ts:71](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L71)

Converts this 64-bit word array to a 32-bit word array.

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

This word array as a 32-bit word array.

***

### create()

> `static` **create**(`words?`, `sigBytes?`): `X64WordArray`

Defined in: [x64-core.ts:62](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L62)

Creates a new X64WordArray instance

#### Parameters

##### words?

[`X64Word`](../wiki/@chr33s.crypto.Class.X64Word)[]

##### sigBytes?

`number`

#### Returns

`X64WordArray`
