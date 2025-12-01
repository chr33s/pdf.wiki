[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / CTR

# Variable: CTR

> `const` **CTR**: `object`

Defined in: [mode-ctr.ts:40](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/mode-ctr.ts#L40)

Counter block mode.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `CTRProcessor` = `CTRProcessor`

### Encryptor

> **Encryptor**: *typeof* `CTRProcessor` = `CTRProcessor`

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
