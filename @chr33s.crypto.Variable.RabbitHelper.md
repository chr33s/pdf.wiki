[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / RabbitHelper

# Variable: RabbitHelper

> `const` **RabbitHelper**: `object`

Defined in: [rabbit.ts:189](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/rabbit.ts#L189)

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
const ciphertext = RabbitHelper.encrypt(message, key, cfg);
    const plaintext  = RabbitHelper.decrypt(ciphertext, key, cfg);
```
