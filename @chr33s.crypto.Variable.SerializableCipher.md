[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / SerializableCipher

# Variable: SerializableCipher

> `const` **SerializableCipher**: `object`

Defined in: [cipher-core.ts:448](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/cipher-core.ts#L448)

A cipher wrapper that returns ciphertext as a serializable cipher params object.

## Type Declaration

### cfg

> **cfg**: `object`

#### cfg.format

> **format**: [`CipherFormat`](../wiki/@chr33s.crypto.Interface.CipherFormat)

### \_parse()

> **\_parse**(`ciphertext`, `format`): [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

#### Parameters

##### ciphertext

`string` | [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

##### format

[`CipherFormat`](../wiki/@chr33s.crypto.Interface.CipherFormat)

#### Returns

[`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

### decrypt()

> **decrypt**(`CipherClass`, `ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Decrypts serialized ciphertext.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### ciphertext

`string` | [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### encrypt()

> **encrypt**(`CipherClass`, `message`, `key`, `cfg?`): [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

Encrypts a message.

#### Parameters

##### CipherClass

*typeof* [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### message

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### key

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

[`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)
