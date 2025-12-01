[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / PasswordBasedCipher

# Variable: PasswordBasedCipher

> `const` **PasswordBasedCipher**: `object`

Defined in: [cipher-core.ts:554](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L554)

A serializable cipher wrapper that derives the key from a password.

## Type Declaration

### cfg

> **cfg**: `object`

#### cfg.format

> **format**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

#### cfg.kdf

> **kdf**: [`KDF`](../wiki/Crypto.Interface.KDF)

### decrypt()

> **decrypt**(`CipherClass`, `ciphertext`, `password`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Decrypts serialized ciphertext using a password.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### password

`string`

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### encrypt()

> **encrypt**(`CipherClass`, `message`, `password`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

Encrypts a message using a password.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### password

`string`

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)
