[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / PasswordBasedCipher

# Variable: PasswordBasedCipher

> `const` **PasswordBasedCipher**: `object`

Defined in: [cipher-core.ts:554](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L554)

A serializable cipher wrapper that derives the key from a password.

## Type Declaration

### cfg

> **cfg**: `object`

#### cfg.format

> **format**: [`CipherFormat`](../wiki/@chr33s.crypto.Interface.CipherFormat)

#### cfg.kdf

> **kdf**: [`KDF`](../wiki/@chr33s.crypto.Interface.KDF)

### decrypt()

> **decrypt**(`CipherClass`, `ciphertext`, `password`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Decrypts serialized ciphertext using a password.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### ciphertext

`string` | [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

##### password

`string`

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### encrypt()

> **encrypt**(`CipherClass`, `message`, `password`, `cfg?`): [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

Encrypts a message using a password.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### message

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### password

`string`

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

[`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)
