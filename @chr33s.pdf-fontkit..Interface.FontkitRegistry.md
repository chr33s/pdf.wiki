[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / [](@chr33s.pdf-fontkit..md) / FontkitRegistry

# Interface: FontkitRegistry

Defined in: [base.ts:87](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/base.ts#L87)

## Properties

### logErrors

> **logErrors**: `boolean`

Defined in: [base.ts:88](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/base.ts#L88)

## Methods

### create()

#### Call Signature

> **create**(`data`, `postscriptName?`): `Promise`\<[`FontInstance`](../wiki/@chr33s.pdf-fontkit..Interface.FontInstance)\>

Defined in: [base.ts:90](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/base.ts#L90)

##### Parameters

###### data

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\> | `ArrayBufferView`\<`ArrayBufferLike`\>

###### postscriptName?

`string`

##### Returns

`Promise`\<[`FontInstance`](../wiki/@chr33s.pdf-fontkit..Interface.FontInstance)\>

#### Call Signature

> **create**(`data`, `postscriptName?`): `Promise`\<[`FontInstance`](../wiki/@chr33s.pdf-fontkit..Interface.FontInstance)\>

Defined in: [base.ts:91](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/base.ts#L91)

##### Parameters

###### data

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\> | `ArrayBufferView`\<`ArrayBufferLike`\>

###### postscriptName?

`string` | `VariationSettings`

##### Returns

`Promise`\<[`FontInstance`](../wiki/@chr33s.pdf-fontkit..Interface.FontInstance)\>

***

### registerFormat()

> **registerFormat**(`format`): `void`

Defined in: [base.ts:89](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/base.ts#L89)

#### Parameters

##### format

`FontConstructor`

#### Returns

`void`
