[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / OFB

# Variable: OFB

> `const` **OFB**: `object`

Defined in: [mode-ofb.ts:36](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/mode-ofb.ts#L36)

Output Feedback block mode.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `OFBProcessor` = `OFBProcessor`

### Encryptor

> **Encryptor**: *typeof* `OFBProcessor` = `OFBProcessor`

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
