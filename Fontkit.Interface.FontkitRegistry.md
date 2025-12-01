[@chr33s/pdf](../wiki/Home) / [@chr33s/fontkit](../wiki/Fontkit) / FontkitRegistry

# Interface: FontkitRegistry

Defined in: [base.ts:79](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/fontkit/src/base.ts#L79)

## Properties

### logErrors

> **logErrors**: `boolean`

Defined in: [base.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/fontkit/src/base.ts#L80)

## Methods

### create()

> **create**(`data`, `postscriptName?`): `Promise`\<[`FontInstance`](../wiki/Fontkit.Interface.FontInstance)\>

Defined in: [base.ts:82](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/fontkit/src/base.ts#L82)

#### Parameters

##### data

`ArrayBuffer` | `Buffer`\<`ArrayBufferLike`\> | `Uint8Array`\<`ArrayBufferLike`\>

##### postscriptName?

`string` | `VariationSettings`

#### Returns

`Promise`\<[`FontInstance`](../wiki/Fontkit.Interface.FontInstance)\>

***

### registerFormat()

> **registerFormat**(`format`): `void`

Defined in: [base.ts:81](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/fontkit/src/base.ts#L81)

#### Parameters

##### format

`FontConstructor`

#### Returns

`void`
