[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / RabbitLegacyHelper

# Variable: RabbitLegacyHelper

> `const` **RabbitLegacyHelper**: `object`

Defined in: [rabbit-legacy.ts:191](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/rabbit-legacy.ts#L191)

Shortcut functions to the cipher's object interface.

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

## Example

```ts
const ciphertext = RabbitLegacyHelper.encrypt(message, key, cfg);
    const plaintext  = RabbitLegacyHelper.decrypt(ciphertext, key, cfg);
```
