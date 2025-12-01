[@chr33s/pdf](../wiki/Home) / [@chr33s/fontkit](../wiki/@chr33s.fontkit) / Glyph

# Interface: Glyph

Defined in: [glyph/glyph.ts:97](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L97)

Glyph objects represent a glyph in the font. They have various properties for accessing metrics and
the actual vector path the glyph represents, and methods for rendering the glyph to a graphics context.

You do not create glyph objects directly. They are created by various methods on the font object.
There are several subclasses of the base Glyph class internally that may be returned depending
on the font format, but they all inherit from this class.

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### \_font

> `protected` **\_font**: `FontLike`

Defined in: [glyph/glyph.ts:101](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L101)

***

### \_metrics

> `protected` **\_metrics**: `GlyphMetrics` \| `null`

Defined in: [glyph/glyph.ts:102](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L102)

***

### codePoints

> **codePoints**: `number`[]

Defined in: [glyph/glyph.ts:100](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L100)

***

### id

> **id**: `number`

Defined in: [glyph/glyph.ts:99](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L99)

***

### isLigature

> **isLigature**: `boolean`

Defined in: [glyph/glyph.ts:104](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L104)

***

### isMark

> **isMark**: `boolean`

Defined in: [glyph/glyph.ts:103](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L103)

## Accessors

### advanceHeight

#### Get Signature

> **get** **advanceHeight**(): `number`

Defined in: [glyph/glyph.ts:287](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L287)

The glyph's advance height.

##### Returns

`number`

***

### advanceWidth

#### Get Signature

> **get** **advanceWidth**(): `number`

Defined in: [glyph/glyph.ts:260](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L260)

The glyph's advance width.

##### Returns

`number`

***

### bbox

#### Get Signature

> **get** **bbox**(): `Readonly`\<`BBox`\>

Defined in: [glyph/glyph.ts:230](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L230)

The glyph’s bounding box, i.e. the rectangle that encloses the
glyph outline as tightly as possible.

##### Returns

`Readonly`\<`BBox`\>

***

### bottomBearing

#### Get Signature

> **get** **bottomBearing**(): `number`

Defined in: [glyph/glyph.ts:323](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L323)

The glyph's bottom side bearing.

##### Returns

`number`

***

### cbox

#### Get Signature

> **get** **cbox**(): `Readonly`\<`BBox`\>

Defined in: [glyph/glyph.ts:220](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L220)

The glyph’s control box.
This is often the same as the bounding box, but is faster to compute.
Because of the way bezier curves are defined, some of the control points
can be outside of the bounding box. Where `bbox` takes this into account,
`cbox` does not. Thus, cbox is less accurate, but faster to compute.
See [here](http://www.freetype.org/freetype2/docs/glyphs/glyphs-6.html#section-2)
for a more detailed description.

##### Returns

`Readonly`\<`BBox`\>

***

### height

#### Get Signature

> **get** **height**(): `number`

Defined in: [glyph/glyph.ts:278](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L278)

The glyph's height.

##### Returns

`number`

***

### layers

#### Get Signature

> **get** **layers**(): `unknown`[]

Defined in: [glyph/glyph.ts:331](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L331)

##### Returns

`unknown`[]

***

### leftBearing

#### Get Signature

> **get** **leftBearing**(): `number`

Defined in: [glyph/glyph.ts:296](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L296)

The glyph's left side bearing.

##### Returns

`number`

***

### ligatureCaretPositions

#### Get Signature

> **get** **ligatureCaretPositions**(): `number`[] \| `null`

Defined in: [glyph/glyph.ts:327](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L327)

##### Returns

`number`[] \| `null`

***

### name

#### Get Signature

> **get** **name**(): `any`

Defined in: [glyph/glyph.ts:370](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L370)

The glyph's name

##### Returns

`any`

***

### path

#### Get Signature

> **get** **path**(): `Path`

Defined in: [glyph/glyph.ts:239](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L239)

A vector Path object representing the glyph outline.

##### Returns

`Path`

***

### rightBearing

#### Get Signature

> **get** **rightBearing**(): `number`

Defined in: [glyph/glyph.ts:314](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L314)

The glyph's right side bearing.

##### Returns

`number`

***

### topBearing

#### Get Signature

> **get** **topBearing**(): `number`

Defined in: [glyph/glyph.ts:305](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L305)

The glyph's top side bearing.

##### Returns

`number`

***

### width

#### Get Signature

> **get** **width**(): `number`

Defined in: [glyph/glyph.ts:269](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L269)

The glyph's width.

##### Returns

`number`

## Methods

### \_getBBox()

> **\_getBBox**(): `Readonly`\<`BBox`\>

Defined in: [glyph/glyph.ts:136](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L136)

#### Returns

`Readonly`\<`BBox`\>

***

### \_getCBox()

> **\_getCBox**(): `Readonly`\<`BBox`\>

Defined in: [glyph/glyph.ts:132](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L132)

#### Returns

`Readonly`\<`BBox`\>

***

### \_getMetrics()

> **\_getMetrics**(`cbox?`): `GlyphMetrics`

Defined in: [glyph/glyph.ts:159](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L159)

#### Parameters

##### cbox?

\{ `height`: `number`; `maxY`: `number`; `width`: `number`; \} | `null`

#### Returns

`GlyphMetrics`

***

### \_getName()

> **\_getName**(): `any`

Defined in: [glyph/glyph.ts:339](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L339)

#### Returns

`any`

***

### \_getPath()

> **\_getPath**(): `Path`

Defined in: [glyph/glyph.ts:128](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L128)

#### Returns

`Path`

***

### \_getTableMetrics()

> **\_getTableMetrics**(`table`): `MetricRecord`

Defined in: [glyph/glyph.ts:140](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L140)

#### Parameters

##### table

`MetricTable`

#### Returns

`MetricRecord`

***

### getImageForSize()

> **getImageForSize**(`_size`): `GlyphImage` \| `null`

Defined in: [glyph/glyph.ts:335](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L335)

#### Parameters

##### \_size

`number`

#### Returns

`GlyphImage` \| `null`

***

### getScaledPath()

> **getScaledPath**(`size`): `Path`

Defined in: [glyph/glyph.ts:250](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L250)

Returns a path scaled to the given font size.

#### Parameters

##### size

`number`

#### Returns

`Path`

***

### render()

> **render**(`ctx`, `size`): `void`

Defined in: [glyph/glyph.ts:379](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/fontkit/src/glyph/glyph.ts#L379)

Renders the glyph to the given graphics context, at the specified font size.

#### Parameters

##### ctx

`CanvasContextLike`

##### size

`number`

#### Returns

`void`
