[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / CTR

# Variable: CTR

> `const` **CTR**: `object`

Defined in: [mode-ctr.ts:40](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/mode-ctr.ts#L40)

Counter block mode.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `CTRProcessor` = `CTRProcessor`

### Encryptor

> **Encryptor**: *typeof* `CTRProcessor` = `CTRProcessor`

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
