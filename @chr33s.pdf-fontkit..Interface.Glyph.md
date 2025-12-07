[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-fontkit](../wiki/@chr33s.pdf-fontkit) / [](@chr33s.pdf-fontkit..md) / Glyph

# Interface: Glyph

Defined in: [glyph/glyph.ts:98](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L98)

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

Defined in: [glyph/glyph.ts:102](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L102)

***

### \_metrics

> `protected` **\_metrics**: `GlyphMetrics` \| `null`

Defined in: [glyph/glyph.ts:103](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L103)

***

### codePoints

> **codePoints**: `number`[]

Defined in: [glyph/glyph.ts:101](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L101)

***

### id

> **id**: `number`

Defined in: [glyph/glyph.ts:100](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L100)

***

### isLigature

> **isLigature**: `boolean`

Defined in: [glyph/glyph.ts:105](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L105)

***

### isMark

> **isMark**: `boolean`

Defined in: [glyph/glyph.ts:104](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L104)

## Accessors

### advanceWidth

#### Get Signature

> **get** **advanceWidth**(): `number`

Defined in: [glyph/glyph.ts:248](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L248)

The glyph's advance width computed synchronously from font tables.
This does not include variation adjustments which may require async operations.
For variation-aware advance width, use getAdvanceWidth() instead.

##### Returns

`number`

***

### layers

#### Get Signature

> **get** **layers**(): `unknown`[]

Defined in: [glyph/glyph.ts:316](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L316)

##### Returns

`unknown`[]

***

### ligatureCaretPositions

#### Get Signature

> **get** **ligatureCaretPositions**(): `number`[] \| `null`

Defined in: [glyph/glyph.ts:312](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L312)

##### Returns

`number`[] \| `null`

***

### name

#### Get Signature

> **get** **name**(): `any`

Defined in: [glyph/glyph.ts:354](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L354)

The glyph's name

##### Returns

`any`

## Methods

### \_getBBox()

> **\_getBBox**(): `Promise`\<`BBox`\>

Defined in: [glyph/glyph.ts:128](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L128)

#### Returns

`Promise`\<`BBox`\>

***

### \_getCBox()

> **\_getCBox**(): `Promise`\<`BBox`\>

Defined in: [glyph/glyph.ts:123](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L123)

#### Returns

`Promise`\<`BBox`\>

***

### \_getMetrics()

> **\_getMetrics**(`cbox?`): `Promise`\<`GlyphMetrics`\>

Defined in: [glyph/glyph.ts:152](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L152)

#### Parameters

##### cbox?

\{ `height`: `number`; `maxY`: `number`; `width`: `number`; \} | `null`

#### Returns

`Promise`\<`GlyphMetrics`\>

***

### \_getName()

> **\_getName**(): `any`

Defined in: [glyph/glyph.ts:324](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L324)

#### Returns

`any`

***

### \_getPath()

> **\_getPath**(): `Promise`\<`Path`\>

Defined in: [glyph/glyph.ts:119](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L119)

#### Returns

`Promise`\<`Path`\>

***

### \_getTableMetrics()

> **\_getTableMetrics**(`table`): `MetricRecord`

Defined in: [glyph/glyph.ts:133](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L133)

#### Parameters

##### table

`MetricTable`

#### Returns

`MetricRecord`

***

### getAdvanceHeight()

> **getAdvanceHeight**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:280](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L280)

The glyph's advance height.

#### Returns

`Promise`\<`number`\>

***

### getAdvanceWidth()

> **getAdvanceWidth**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:259](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L259)

The glyph's advance width.

#### Returns

`Promise`\<`number`\>

***

### getBBox()

> **getBBox**(): `Promise`\<`BBox`\>

Defined in: [glyph/glyph.ts:220](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L220)

The glyph's bounding box, i.e. the rectangle that encloses the
glyph outline as tightly as possible.

#### Returns

`Promise`\<`BBox`\>

***

### getBottomBearing()

> **getBottomBearing**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:308](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L308)

The glyph's bottom side bearing.

#### Returns

`Promise`\<`number`\>

***

### getCBox()

> **getCBox**(): `Promise`\<`BBox`\>

Defined in: [glyph/glyph.ts:212](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L212)

The glyph's control box.
This is often the same as the bounding box, but is faster to compute.
Because of the way bezier curves are defined, some of the control points
can be outside of the bounding box. Where `bbox` takes this into account,
`cbox` does not. Thus, cbox is less accurate, but faster to compute.
See [here](http://www.freetype.org/freetype2/docs/glyphs/glyphs-6.html#section-2)
for a more detailed description.

#### Returns

`Promise`\<`BBox`\>

***

### getHeight()

> **getHeight**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:273](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L273)

The glyph's height.

#### Returns

`Promise`\<`number`\>

***

### getImageForSize()

> **getImageForSize**(`_size`): `GlyphImage` \| `null`

Defined in: [glyph/glyph.ts:320](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L320)

#### Parameters

##### \_size

`number`

#### Returns

`GlyphImage` \| `null`

***

### getLeftBearing()

> **getLeftBearing**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:287](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L287)

The glyph's left side bearing.

#### Returns

`Promise`\<`number`\>

***

### getPath()

> **getPath**(): `Promise`\<`Path`\>

Defined in: [glyph/glyph.ts:227](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L227)

A vector Path object representing the glyph outline.

#### Returns

`Promise`\<`Path`\>

***

### getRightBearing()

> **getRightBearing**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:301](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L301)

The glyph's right side bearing.

#### Returns

`Promise`\<`number`\>

***

### getScaledPath()

> **getScaledPath**(`size`): `Promise`\<`Path`\>

Defined in: [glyph/glyph.ts:236](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L236)

Returns a path scaled to the given font size.

#### Parameters

##### size

`number`

#### Returns

`Promise`\<`Path`\>

***

### getTopBearing()

> **getTopBearing**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:294](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L294)

The glyph's top side bearing.

#### Returns

`Promise`\<`number`\>

***

### getWidth()

> **getWidth**(): `Promise`\<`number`\>

Defined in: [glyph/glyph.ts:266](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L266)

The glyph's width.

#### Returns

`Promise`\<`number`\>

***

### render()

> **render**(`ctx`, `size`): `Promise`\<`void`\>

Defined in: [glyph/glyph.ts:361](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/fontkit/src/glyph/glyph.ts#L361)

Renders the glyph to the given graphics context, at the specified font size.

#### Parameters

##### ctx

`CanvasContextLike`

##### size

`number`

#### Returns

`Promise`\<`void`\>
