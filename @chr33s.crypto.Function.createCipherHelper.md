[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / createCipherHelper

# Function: createCipherHelper()

> **createCipherHelper**(`CipherClass`): `object`

Defined in: [cipher-core.ts:623](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L623)

Creates shortcut functions to a cipher's object interface.

## Parameters

### CipherClass

*typeof* [`StreamCipher`](../wiki/@chr33s.crypto.Class.StreamCipher) | *typeof* [`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

## Returns

`object`

### decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Parameters

##### ciphertext

`string` | [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

##### key

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

#### Parameters

##### message

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### key

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### cfg?

[`CipherConfig`](../wiki/@chr33s.crypto.Interface.CipherConfig)

#### Returns

[`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)
