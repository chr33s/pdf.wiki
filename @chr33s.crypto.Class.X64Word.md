[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / X64Word

# Class: X64Word

Defined in: [x64-core.ts:11](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L11)

A 64-bit word.

## Constructors

### Constructor

> **new X64Word**(`high`, `low`): `X64Word`

Defined in: [x64-core.ts:21](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L21)

Initializes a newly created 64-bit word.

#### Parameters

##### high

`number`

The high 32 bits.

##### low

`number`

The low 32 bits.

#### Returns

`X64Word`

## Properties

### high

> **high**: `number`

Defined in: [x64-core.ts:12](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L12)

***

### low

> **low**: `number`

Defined in: [x64-core.ts:13](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L13)

## Methods

### clone()

> **clone**(): `X64Word`

Defined in: [x64-core.ts:36](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L36)

Creates a clone of this X64Word.

#### Returns

`X64Word`

***

### create()

> `static` **create**(`high`, `low`): `X64Word`

Defined in: [x64-core.ts:29](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/x64-core.ts#L29)

Creates a new X64Word instance

#### Parameters

##### high

`number`

##### low

`number`

#### Returns

`X64Word`
