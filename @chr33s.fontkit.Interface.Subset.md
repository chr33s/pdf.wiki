[@chr33s/pdf](../wiki/Home) / [@chr33s/fontkit](../wiki/@chr33s.fontkit) / Subset

# Abstract Interface: Subset\<TFont\>

Defined in: [subset/subset.ts:7](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L7)

## Type Parameters

### TFont

`TFont` *extends* `FontLike` = `FontLike`

## Properties

### font

> `protected` **font**: `TFont`

Defined in: [subset/subset.ts:8](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L8)

***

### glyphs

> `protected` **glyphs**: `number`[]

Defined in: [subset/subset.ts:9](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L9)

***

### mapping

> `protected` **mapping**: `Record`\<`number`, `number`\>

Defined in: [subset/subset.ts:10](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L10)

***

### tables

> `protected` **tables**: `string`[]

Defined in: [subset/subset.ts:11](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L11)

## Methods

### encode()

> `abstract` `protected` **encode**(`stream`): `void`

Defined in: [subset/subset.ts:52](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L52)

#### Parameters

##### stream

`EncodeStream`

#### Returns

`void`

***

### encodeBuffer()

> **encodeBuffer**(): `Uint8Array`

Defined in: [subset/subset.ts:43](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L43)

Encode the subset to a Uint8Array buffer.

#### Returns

`Uint8Array`

***

### includeGlyph()

> **includeGlyph**(`target`): `number`

Defined in: [subset/subset.ts:23](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L23)

#### Parameters

##### target

`GlyphInput`

#### Returns

`number`

***

### includeTable()

> **includeTable**(`table`): `void`

Defined in: [subset/subset.ts:34](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/fontkit/src/subset/subset.ts#L34)

#### Parameters

##### table

`unknown`

#### Returns

`void`
