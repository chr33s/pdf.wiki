[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / EvpKDF

# Class: EvpKDF

Defined in: [evpkdf.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/evpkdf.ts#L22)

EVP key derivation function implementation.

## Constructors

### Constructor

> **new EvpKDF**(`cfg?`): `EvpKDF`

Defined in: [evpkdf.ts:39](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/evpkdf.ts#L39)

Initializes a newly created key derivation function.

#### Parameters

##### cfg?

[`EvpKDFConfig`](../wiki/Crypto.Interface.EvpKDFConfig)

Configuration options.

#### Returns

`EvpKDF`

## Properties

### defaultCfg

> `static` **defaultCfg**: `Required`\<[`EvpKDFConfig`](../wiki/Crypto.Interface.EvpKDFConfig)\>

Defined in: [evpkdf.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/evpkdf.ts#L28)

Default configuration.

## Methods

### compute()

> **compute**(`password`, `salt`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [evpkdf.ts:60](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/evpkdf.ts#L60)

Derives a key from a password.

#### Parameters

##### password

The password.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### salt

A salt.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The derived key.

***

### create()

> `static` **create**(`cfg?`): `EvpKDF`

Defined in: [evpkdf.ts:49](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/evpkdf.ts#L49)

Creates a new EvpKDF instance.

#### Parameters

##### cfg?

[`EvpKDFConfig`](../wiki/Crypto.Interface.EvpKDFConfig)

#### Returns

`EvpKDF`
