[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / KDF

# Interface: KDF

Defined in: [cipher-core.ts:51](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L51)

KDF interface

## Methods

### execute()

> **execute**(`password`, `keySize`, `ivSize`, `salt?`, `hasher?`): [`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)

Defined in: [cipher-core.ts:52](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L52)

#### Parameters

##### password

`string`

##### keySize

`number`

##### ivSize

`number`

##### salt?

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### hasher?

`unknown`

#### Returns

[`CipherParams`](../wiki/@chr33s.crypto.Class.CipherParams)
