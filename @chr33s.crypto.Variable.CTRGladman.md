[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / CTRGladman

# Variable: CTRGladman

> `const` **CTRGladman**: `object`

Defined in: [mode-ctr-gladman.ts:85](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/mode-ctr-gladman.ts#L85)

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
