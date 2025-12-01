[@chr33s/pdf](../wiki/Home) / [@chr33s/fontkit](../wiki/@chr33s.fontkit) / GlyphRun

# Interface: GlyphRun

Defined in: [layout/glyph-run.ts:10](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L10)

Represents a run of Glyph and GlyphPosition objects.
Returned by the font layout method.

## Properties

### direction

> **direction**: `string`

Defined in: [layout/glyph-run.ts:15](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L15)

***

### features

> **features**: `Record`\<`string`, `boolean`\>

Defined in: [layout/glyph-run.ts:16](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L16)

***

### glyphs

> **glyphs**: [`Glyph`](../wiki/@chr33s.fontkit.Interface.Glyph)[]

Defined in: [layout/glyph-run.ts:11](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L11)

***

### language

> **language**: `string` \| `null`

Defined in: [layout/glyph-run.ts:14](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L14)

***

### positions

> **positions**: `GlyphPosition`[] \| `null`

Defined in: [layout/glyph-run.ts:12](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L12)

***

### script

> **script**: `string` \| `string`[]

Defined in: [layout/glyph-run.ts:13](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L13)

## Accessors

### advanceHeight

#### Get Signature

> **get** **advanceHeight**(): `number`

Defined in: [layout/glyph-run.ts:96](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L96)

The total advance height of the run.

##### Returns

`number`

***

### advanceWidth

#### Get Signature

> **get** **advanceWidth**(): `number`

Defined in: [layout/glyph-run.ts:79](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L79)

The total advance width of the run.

##### Returns

`number`

***

### bbox

#### Get Signature

> **get** **bbox**(): `BBox`

Defined in: [layout/glyph-run.ts:113](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/layout/glyph-run.ts#L113)

The bounding box containing all glyphs in the run.

##### Returns

`BBox`
