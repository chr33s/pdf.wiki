[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / Padding

# Interface: Padding

Defined in: [cipher-core.ts:35](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L35)

Padding interface

## Methods

### pad()

> **pad**(`data`, `blockSize`): `void`

Defined in: [cipher-core.ts:36](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L36)

#### Parameters

##### data

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

##### blockSize

`number`

#### Returns

`void`

***

### unpad()

> **unpad**(`data`): `void`

Defined in: [cipher-core.ts:37](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/cipher-core.ts#L37)

#### Parameters

##### data

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### Returns

`void`
