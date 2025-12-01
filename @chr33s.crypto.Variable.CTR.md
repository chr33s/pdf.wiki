[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / CTR

# Variable: CTR

> `const` **CTR**: `object`

Defined in: [mode-ctr.ts:40](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/mode-ctr.ts#L40)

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
