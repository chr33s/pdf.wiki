[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / SerializableCipher

# Variable: SerializableCipher

> `const` **SerializableCipher**: `object`

Defined in: [cipher-core.ts:448](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L448)

A cipher wrapper that returns ciphertext as a serializable cipher params object.

## Type Declaration

### cfg

> **cfg**: `object`

#### cfg.format

> **format**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

### \_parse()

> **\_parse**(`ciphertext`, `format`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

#### Parameters

##### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### format

[`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

#### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### decrypt()

> **decrypt**(`CipherClass`, `ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Decrypts serialized ciphertext.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### encrypt()

> **encrypt**(`CipherClass`, `message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

Encrypts a message.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)
