[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / [](@chr33s.pdf-fontkit..md) / Fontkit

# Interface: Fontkit

Defined in: [types.ts:257](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/types.ts#L257)

Fontkit registry interface for creating fonts

## Methods

### create()

> **create**(`buffer`, `postscriptName?`): `Promise`\<[`Font`](../wiki/@chr33s.pdf-fontkit..Interface.Font)\>

Defined in: [types.ts:258](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/types.ts#L258)

#### Parameters

##### buffer

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\> | `ArrayBufferView`\<`ArrayBufferLike`\>

##### postscriptName?

`string`

#### Returns

`Promise`\<[`Font`](../wiki/@chr33s.pdf-fontkit..Interface.Font)\>
