[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / FontkitRegistry

# Interface: FontkitRegistry

Defined in: [base.ts:80](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/fontkit/src/base.ts#L80)

## Properties

### logErrors

> **logErrors**: `boolean`

Defined in: [base.ts:81](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/fontkit/src/base.ts#L81)

## Methods

### create()

> **create**(`data`, `postscriptName?`): `Promise`\<[`FontInstance`](../wiki/@chr33s.pdf-fontkit.Interface.FontInstance)\>

Defined in: [base.ts:83](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/fontkit/src/base.ts#L83)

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

Defined in: [base.ts:82](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/fontkit/src/base.ts#L82)

#### Parameters

##### format

`FontConstructor`

#### Returns

`void`
