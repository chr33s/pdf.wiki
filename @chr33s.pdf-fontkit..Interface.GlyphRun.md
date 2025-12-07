[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / [](@chr33s.pdf-fontkit..md) / GlyphRun

# Interface: GlyphRun

Defined in: [layout/glyph-run.ts:10](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L10)

Represents a run of Glyph and GlyphPosition objects.
Returned by the font layout method.

## Properties

### direction

> **direction**: `string`

Defined in: [layout/glyph-run.ts:15](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L15)

***

### features

> **features**: `Record`\<`string`, `boolean`\>

Defined in: [layout/glyph-run.ts:16](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L16)

***

### glyphs

> **glyphs**: [`Glyph`](../wiki/@chr33s.pdf-fontkit..Interface.Glyph)[]

Defined in: [layout/glyph-run.ts:11](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L11)

***

### language

> **language**: `string` \| `null`

Defined in: [layout/glyph-run.ts:14](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L14)

***

### positions

> **positions**: `GlyphPosition`[] \| `null`

Defined in: [layout/glyph-run.ts:12](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L12)

***

### script

> **script**: `string` \| `string`[]

Defined in: [layout/glyph-run.ts:13](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L13)

## Accessors

### advanceHeight

#### Get Signature

> **get** **advanceHeight**(): `number`

Defined in: [layout/glyph-run.ts:67](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L67)

The total advance height of the run.

##### Returns

`number`

***

### advanceWidth

#### Get Signature

> **get** **advanceWidth**(): `number`

Defined in: [layout/glyph-run.ts:51](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L51)

The total advance width of the run.

##### Returns

`number`

## Methods

### getBBox()

> **getBBox**(): `Promise`\<`BBox`\>

Defined in: [layout/glyph-run.ts:83](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/fontkit/src/layout/glyph-run.ts#L83)

The bounding box containing all glyphs in the run.

#### Returns

`Promise`\<`BBox`\>
