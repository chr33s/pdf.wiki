[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFFont

# Class: PDFFont

Defined in: [packages/pdf/src/api/pdf-font.ts:25](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L25)

Represents a font that has been embedded in a [[PDFDocument]].

## Implements

- [`Embeddable`](../wiki/@chr33s.pdf..Interface.Embeddable)

## Properties

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

Defined in: [packages/pdf/src/api/pdf-font.ts:42](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L42)

The document to which this font belongs.

***

### name

> `readonly` **name**: `string`

Defined in: [packages/pdf/src/api/pdf-font.ts:45](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L45)

The name of this font.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/api/pdf-font.ts:39](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L39)

The unique reference assigned to this font within the document.

## Methods

### embed()

> **embed**(): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-font.ts:163](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L163)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFDocument.save]] and [[PDFDocument.saveAsBase64]] methods will
> automatically ensure all fonts get embedded.

Embed this font in its document.

#### Returns

`Promise`\<`void`\>

Resolves when the embedding is complete.

#### Implementation of

[`Embeddable`](../wiki/@chr33s.pdf..Interface.Embeddable).[`embed`](../wiki/@chr33s.pdf..Interface.Embeddable#embed)

***

### encodeText()

> **encodeText**(`text`): `Promise`\<[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)\>

Defined in: [packages/pdf/src/api/pdf-font.ts:74](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L74)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFPage.drawText]] method will automatically encode the text it is
> given.

Encodes a string of text in this font.

#### Parameters

##### text

`string`

#### Returns

`Promise`\<[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString)\>

The encoded text as a hex string.

***

### encodeTextWithPositioning()

> **encodeTextWithPositioning**(`text`): `Promise`\<[`EncodedText`](../wiki/@chr33s.pdf..TypeAlias.EncodedText)\>

Defined in: [packages/pdf/src/api/pdf-font.ts:85](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L85)

Encode a string of text, returning either a simple hex string (when no
kerning adjustments are needed) or a `PDFArray` suitable for the `TJ`
operator when kerning adjustments are required.

#### Parameters

##### text

`string`

#### Returns

`Promise`\<[`EncodedText`](../wiki/@chr33s.pdf..TypeAlias.EncodedText)\>

***

### getCharacterSet()

> **getCharacterSet**(): `number`[]

Defined in: [packages/pdf/src/api/pdf-font.ts:146](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L146)

Get the set of unicode code points that can be represented by this font.

#### Returns

`number`[]

The set of unicode code points supported by this font.

***

### heightAtSize()

> **heightAtSize**(`size`, `options?`): `number`

Defined in: [packages/pdf/src/api/pdf-font.ts:122](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L122)

Measure the height of this font at a given size. For example:
```js
const height = font.heightAtSize(24)
```

The `options.descender` value controls whether or not the font's
descender is included in the height calculation.

#### Parameters

##### size

`number`

##### options?

###### descender?

`boolean`

#### Returns

`number`

The height of this font at the given size.

***

### sizeAtHeight()

> **sizeAtHeight**(`height`): `number`

Defined in: [packages/pdf/src/api/pdf-font.ts:137](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L137)

Compute the font size at which this font is a given height. For example:
```js
const fontSize = font.sizeAtHeight(12)
```

#### Parameters

##### height

`number`

#### Returns

`number`

The font size at which this font is the given height.

***

### widthOfTextAtSize()

> **widthOfTextAtSize**(`text`, `size`): `Promise`\<`number`\>

Defined in: [packages/pdf/src/api/pdf-font.ts:105](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L105)

Measure the width of a string of text drawn in this font at a given size.
For example:
```js
const width = font.widthOfTextAtSize('Foo Bar Qux Baz', 36)
```

#### Parameters

##### text

`string`

##### size

`number`

#### Returns

`Promise`\<`number`\>

The width of the string of text when drawn in this font at the
         given size.

***

### of()

> `static` **of**(`ref`, `doc`, `embedder`): `PDFFont`

Defined in: [packages/pdf/src/api/pdf-font.ts:35](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-font.ts#L35)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.embedFont]] and
> [[PDFDocument.embedStandardFont]] methods, which will create instances
> of [[PDFFont]] for you.

Create an instance of [[PDFFont]] from an existing ref and embedder

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

##### embedder

`FontEmbedder`

#### Returns

`PDFFont`
