[@chr33s/pdf](../wiki/Home) / [@chr33s/fontkit](../wiki/@chr33s.fontkit) / FontkitRegistry

# Interface: FontkitRegistry

Defined in: [base.ts:79](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L79)

## Properties

### logErrors

> **logErrors**: `boolean`

Defined in: [base.ts:80](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L80)

## Methods

### create()

> **create**(`data`, `postscriptName?`): `Promise`\<[`FontInstance`](../wiki/@chr33s.fontkit.Interface.FontInstance)\>

Defined in: [base.ts:82](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L82)

#### Parameters

##### data

`ArrayBuffer` | `Buffer`\<`ArrayBufferLike`\> | `Uint8Array`\<`ArrayBufferLike`\>

##### postscriptName?

`string` | `VariationSettings`

#### Returns

`Promise`\<[`FontInstance`](../wiki/@chr33s.fontkit.Interface.FontInstance)\>

***

### registerFormat()

> **registerFormat**(`format`): `void`

Defined in: [base.ts:81](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/base.ts#L81)

#### Parameters

##### format

`FontConstructor`

#### Returns

`void`
