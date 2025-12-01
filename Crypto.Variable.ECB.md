[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / ECB

# Variable: ECB

> `const` **ECB**: `object`

Defined in: [mode-ecb.ts:27](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/mode-ecb.ts#L27)

Electronic Codebook block mode.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `ECBDecryptor` = `ECBDecryptor`

### Encryptor

> **Encryptor**: *typeof* `ECBEncryptor` = `ECBEncryptor`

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
