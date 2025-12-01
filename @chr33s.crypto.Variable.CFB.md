[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / CFB

# Variable: CFB

> `const` **CFB**: `object`

Defined in: [mode-cfb.ts:100](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/mode-cfb.ts#L100)

Cipher Feedback block mode.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `CFBDecryptor` = `CFBDecryptor`

### Encryptor

> **Encryptor**: *typeof* `CFBEncryptor` = `CFBEncryptor`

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
