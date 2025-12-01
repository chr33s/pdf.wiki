[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / pbkdf2

# Function: pbkdf2()

> **pbkdf2**(`password`, `salt`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [pbkdf2.ts:128](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/pbkdf2.ts#L128)

Computes the Password-Based Key Derivation Function 2.

## Parameters

### password

The password.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### salt

A salt.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### cfg?

[`PBKDF2Config`](../wiki/@chr33s.crypto.Interface.PBKDF2Config)

The configuration options to use for this computation.

## Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The derived key.

## Example

```ts
const key = pbkdf2(password, salt);
    const key = pbkdf2(password, salt, { keySize: 8 });
    const key = pbkdf2(password, salt, { keySize: 8, iterations: 1000 });
```
