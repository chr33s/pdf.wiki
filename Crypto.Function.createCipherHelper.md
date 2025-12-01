[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / createCipherHelper

# Function: createCipherHelper()

> **createCipherHelper**(`CipherClass`): `object`

Defined in: [cipher-core.ts:623](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L623)

Creates shortcut functions to a cipher's object interface.

## Parameters

### CipherClass

*typeof* [`StreamCipher`](../wiki/Crypto.Class.StreamCipher) | *typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

## Returns

`object`

### decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Parameters

##### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

#### Parameters

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

#### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)
