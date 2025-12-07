[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / Fontkit

# Interface: Fontkit

Defined in: [types.ts:257](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/fontkit/src/types.ts#L257)

Fontkit registry interface for creating fonts

## Methods

### create()

> **create**(`buffer`, `postscriptName?`): `Promise`\<[`Font`](../wiki/@chr33s.pdf-fontkit.Interface.Font)\>

Defined in: [types.ts:258](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/fontkit/src/types.ts#L258)

#### Parameters

##### buffer

`ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\> | `ArrayBufferView`\<`ArrayBufferLike`\>

##### postscriptName?

`string`

#### Returns

`Promise`\<[`Font`](../wiki/@chr33s.pdf-fontkit.Interface.Font)\>
