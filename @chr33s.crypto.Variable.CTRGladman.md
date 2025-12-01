[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / CTRGladman

# Variable: CTRGladman

> `const` **CTRGladman**: `object`

Defined in: [mode-ctr-gladman.ts:85](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/mode-ctr-gladman.ts#L85)

Counter block mode compatible with Dr Brian Gladman fileenc.c.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `CTRGladmanProcessor` = `CTRGladmanProcessor`

### Encryptor

> **Encryptor**: *typeof* `CTRGladmanProcessor` = `CTRGladmanProcessor`

### createDecryptor()

> **createDecryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

### createEncryptor()

> **createEncryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/@chr33s.crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/@chr33s.crypto.Class.BlockCipherMode)
