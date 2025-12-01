[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / PBKDF2

# Class: PBKDF2

Defined in: [pbkdf2.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L29)

Password-Based Key Derivation Function 2 algorithm.

## Constructors

### Constructor

> **new PBKDF2**(`cfg`): `PBKDF2`

Defined in: [pbkdf2.ts:43](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L43)

Initializes a newly created key derivation function.

#### Parameters

##### cfg

[`PBKDF2Config`](../wiki/Crypto.Interface.PBKDF2Config) = `{}`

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

> **compute**(`password`, `salt`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [pbkdf2.ts:64](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L64)

Computes the Password-Based Key Derivation Function 2.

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

#### Example

```ts
const key = kdf.compute(password, salt);
```
