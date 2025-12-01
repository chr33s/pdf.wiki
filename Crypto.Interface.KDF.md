[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / KDF

# Interface: KDF

Defined in: [cipher-core.ts:51](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L51)

KDF interface

## Methods

### execute()

> **execute**(`password`, `keySize`, `ivSize`, `salt?`, `hasher?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

Defined in: [cipher-core.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L52)

#### Parameters

##### password

`string`

##### keySize

`number`

##### ivSize

`number`

##### salt?

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### hasher?

`unknown`

#### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)
