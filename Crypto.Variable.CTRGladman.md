[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / CTRGladman

# Variable: CTRGladman

> `const` **CTRGladman**: `object`

Defined in: [mode-ctr-gladman.ts:85](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/mode-ctr-gladman.ts#L85)

Counter block mode compatible with Dr Brian Gladman fileenc.c.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `CTRGladmanProcessor` = `CTRGladmanProcessor`

### Encryptor

> **Encryptor**: *typeof* `CTRGladmanProcessor` = `CTRGladmanProcessor`

### createDecryptor()

> **createDecryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

### createEncryptor()

> **createEncryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

#### Parameters

##### cipher

[`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

##### iv?

`number`[]

#### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)
