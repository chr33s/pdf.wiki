[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / pbkdf2

# Function: pbkdf2()

> **pbkdf2**(`password`, `salt`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [pbkdf2.ts:128](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/pbkdf2.ts#L128)

Computes the Password-Based Key Derivation Function 2.

## Parameters

### password

The password.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

### salt

A salt.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

### cfg?

[`PBKDF2Config`](../wiki/Crypto.Interface.PBKDF2Config)

The configuration options to use for this computation.

## Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The derived key.

## Example

```ts
const key = pbkdf2(password, salt);
    const key = pbkdf2(password, salt, { keySize: 8 });
    const key = pbkdf2(password, salt, { keySize: 8, iterations: 1000 });
```
