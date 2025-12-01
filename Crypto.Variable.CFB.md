[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / CFB

# Variable: CFB

> `const` **CFB**: `object`

Defined in: [mode-cfb.ts:100](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/mode-cfb.ts#L100)

Cipher Feedback block mode.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `CFBDecryptor` = `CFBDecryptor`

### Encryptor

> **Encryptor**: *typeof* `CFBEncryptor` = `CFBEncryptor`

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
