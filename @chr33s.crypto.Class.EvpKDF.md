[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / EvpKDF

# Class: EvpKDF

Defined in: [evpkdf.ts:22](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/evpkdf.ts#L22)

EVP key derivation function implementation.

## Constructors

### Constructor

> **new EvpKDF**(`cfg?`): `EvpKDF`

Defined in: [evpkdf.ts:39](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/evpkdf.ts#L39)

Initializes a newly created key derivation function.

#### Parameters

##### cfg?

[`EvpKDFConfig`](../wiki/@chr33s.crypto.Interface.EvpKDFConfig)

Configuration options.

#### Returns

`EvpKDF`

## Properties

### defaultCfg

> `static` **defaultCfg**: `Required`\<[`EvpKDFConfig`](../wiki/@chr33s.crypto.Interface.EvpKDFConfig)\>

Defined in: [evpkdf.ts:28](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/evpkdf.ts#L28)

Default configuration.

## Methods

### compute()

> **compute**(`password`, `salt`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [evpkdf.ts:60](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/evpkdf.ts#L60)

Derives a key from a password.

#### Parameters

##### password

The password.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### salt

A salt.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The derived key.

***

### create()

> `static` **create**(`cfg?`): `EvpKDF`

Defined in: [evpkdf.ts:49](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/evpkdf.ts#L49)

Creates a new EvpKDF instance.

#### Parameters

##### cfg?

[`EvpKDFConfig`](../wiki/@chr33s.crypto.Interface.EvpKDFConfig)

#### Returns

`EvpKDF`
