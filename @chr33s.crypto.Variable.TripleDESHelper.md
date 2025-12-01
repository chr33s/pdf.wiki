[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / TripleDESHelper

# Variable: TripleDESHelper

> `const` **TripleDESHelper**: `object`

Defined in: [tripledes.ts:764](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/tripledes.ts#L764)

Shortcut functions to the cipher's object interface.

## Type Declaration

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

## Example

```ts
const ciphertext = TripleDESHelper.encrypt(message, key, cfg);
    const plaintext  = TripleDESHelper.decrypt(ciphertext, key, cfg);
```
