[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / PBKDF2

# Class: PBKDF2

Defined in: [pbkdf2.ts:29](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/pbkdf2.ts#L29)

Password-Based Key Derivation Function 2 algorithm.

## Constructors

### Constructor

> **new PBKDF2**(`cfg`): `PBKDF2`

Defined in: [pbkdf2.ts:43](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/pbkdf2.ts#L43)

Initializes a newly created key derivation function.

#### Parameters

##### cfg

[`PBKDF2Config`](../wiki/@chr33s.crypto.Interface.PBKDF2Config) = `{}`

The configuration options to use for the derivation.

#### Returns

`PBKDF2`

#### Example

```ts
const kdf = new PBKDF2();
    const kdf = new PBKDF2({ keySize: 8 });
    const kdf = new PBKDF2({ keySize: 8, iterations: 1000 });
```

## Methods

### compute()

> **compute**(`password`, `salt`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [pbkdf2.ts:64](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/pbkdf2.ts#L64)

Computes the Password-Based Key Derivation Function 2.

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

#### Example

```ts
const key = kdf.compute(password, salt);
```
