[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / RC4Helper

# Variable: RC4Helper

> `const` **RC4Helper**: `object`

Defined in: [rc4.ts:126](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/rc4.ts#L126)

Shortcut functions to RC4 cipher's object interface.

## Type Declaration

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
