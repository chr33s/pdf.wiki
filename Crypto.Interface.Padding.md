[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / Padding

# Interface: Padding

Defined in: [cipher-core.ts:35](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L35)

Padding interface

## Methods

### pad()

> **pad**(`data`, `blockSize`): `void`

Defined in: [cipher-core.ts:36](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L36)

#### Parameters

##### data

[`WordArray`](../wiki/Crypto.Class.WordArray)

##### blockSize

`number`

#### Returns

`void`

***

### unpad()

> **unpad**(`data`): `void`

Defined in: [cipher-core.ts:37](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/cipher-core.ts#L37)

#### Parameters

##### data

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

`void`
