[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / FontkitRegistry

# Interface: FontkitRegistry

Defined in: [base.ts:80](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/fontkit/src/base.ts#L80)

## Properties

### logErrors

> **logErrors**: `boolean`

Defined in: [base.ts:81](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/fontkit/src/base.ts#L81)

## Methods

### create()

> **create**(`data`, `postscriptName?`): `Promise`\<[`FontInstance`](../wiki/@chr33s.pdf-fontkit.Interface.FontInstance)\>

Defined in: [base.ts:83](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/fontkit/src/base.ts#L83)

#### Parameters

##### data

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\> | `ArrayBufferView`\<`ArrayBufferLike`\>

##### postscriptName?

`string` | `VariationSettings`

#### Returns

`Promise`\<[`FontInstance`](../wiki/@chr33s.pdf-fontkit.Interface.FontInstance)\>

***

### registerFormat()

> **registerFormat**(`format`): `void`

Defined in: [base.ts:82](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/fontkit/src/base.ts#L82)

#### Parameters

##### format

`FontConstructor`

#### Returns

`void`
