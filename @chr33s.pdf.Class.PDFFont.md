[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFFont

# Class: PDFFont

Defined in: [packages/pdf/src/api/pdf-font.ts:11](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L11)

Represents a font that has been embedded in a [[PDFDocument]].

## Implements

- [`Embeddable`](../wiki/@chr33s.pdf.Interface.Embeddable)

## Properties

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

Defined in: [packages/pdf/src/api/pdf-font.ts:31](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L31)

The document to which this font belongs.

***

### name

> `readonly` **name**: `string`

Defined in: [packages/pdf/src/api/pdf-font.ts:34](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L34)

The name of this font.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/pdf-font.ts:28](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L28)

The unique reference assigned to this font within the document.

## Methods

### embed()

> **embed**(): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-font.ts:142](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L142)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFDocument.save]] and [[PDFDocument.saveAsBase64]] methods will
> automatically ensure all fonts get embedded.

Embed this font in its document.

#### Returns

`Promise`\<`void`\>

Resolves when the embedding is complete.

#### Implementation of

[`Embeddable`](../wiki/@chr33s.pdf.Interface.Embeddable).[`embed`](../wiki/@chr33s.pdf.Interface.Embeddable#embed)

***

### encodeText()

> **encodeText**(`text`): `Promise`\<[`PDFHexString`](../wiki/@chr33s.pdf.Class.PDFHexString)\>

Defined in: [packages/pdf/src/api/pdf-font.ts:64](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L64)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFPage.drawText]] method will automatically encode the text it is
> given.

Encodes a string of text in this font.

#### Parameters

##### text

`string`

The text to be encoded.

#### Returns

`Promise`\<[`PDFHexString`](../wiki/@chr33s.pdf.Class.PDFHexString)\>

The encoded text as a hex string.

***

### getCharacterSet()

> **getCharacterSet**(): `number`[]

Defined in: [packages/pdf/src/api/pdf-font.ts:125](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L125)

Get the set of unicode code points that can be represented by this font.

#### Returns

`number`[]

The set of unicode code points supported by this font.

***

### heightAtSize()

> **heightAtSize**(`size`, `options?`): `number`

Defined in: [packages/pdf/src/api/pdf-font.ts:100](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L100)

Measure the height of this font at a given size. For example:
```js
const height = font.heightAtSize(24)
```

The `options.descender` value controls whether or not the font's
descender is included in the height calculation.

#### Parameters

##### size

`number`

The font size to be used for this measurement.

##### options?

The options to be used when computing this measurement.

###### descender?

`boolean`

#### Returns

`number`

The height of this font at the given size.

***

### sizeAtHeight()

> **sizeAtHeight**(`height`): `number`

Defined in: [packages/pdf/src/api/pdf-font.ts:116](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L116)

Compute the font size at which this font is a given height. For example:
```js
const fontSize = font.sizeAtHeight(12)
```

#### Parameters

##### height

`number`

The height to be used for this calculation.

#### Returns

`number`

The font size at which this font is the given height.

***

### widthOfTextAtSize()

> **widthOfTextAtSize**(`text`, `size`): `Promise`\<`number`\>

Defined in: [packages/pdf/src/api/pdf-font.ts:81](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L81)

Measure the width of a string of text drawn in this font at a given size.
For example:
```js
const width = font.widthOfTextAtSize('Foo Bar Qux Baz', 36)
```

#### Parameters

##### text

`string`

The string of text to be measured.

##### size

`number`

The font size to be used for this measurement.

#### Returns

`Promise`\<`number`\>

The width of the string of text when drawn in this font at the
         given size.

***

### of()

> `static` **of**(`ref`, `doc`, `embedder`): `PDFFont`

Defined in: [packages/pdf/src/api/pdf-font.ts:24](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-font.ts#L24)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.embedFont]] and
> [[PDFDocument.embedStandardFont]] methods, which will create instances
> of [[PDFFont]] for you.

Create an instance of [[PDFFont]] from an existing ref and embedder

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The unique reference for this font.

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

The document to which the font will belong.

##### embedder

`FontEmbedder`

The embedder that will be used to embed the font.

#### Returns

`PDFFont`
