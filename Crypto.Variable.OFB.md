[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / OFB

# Variable: OFB

> `const` **OFB**: `object`

Defined in: [mode-ofb.ts:36](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/mode-ofb.ts#L36)

Output Feedback block mode.

## Type Declaration

### Decryptor

> **Decryptor**: *typeof* `OFBProcessor` = `OFBProcessor`

### Encryptor

> **Encryptor**: *typeof* `OFBProcessor` = `OFBProcessor`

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
