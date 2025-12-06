[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFImage

# Class: PDFImage

Defined in: [packages/pdf/src/api/pdf-image.ts:11](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L11)

Represents an image that has been embedded in a [[PDFDocument]].

## Implements

- [`Embeddable`](../wiki/@chr33s.pdf.Interface.Embeddable)

## Properties

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

Defined in: [packages/pdf/src/api/pdf-image.ts:30](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L30)

The document to which this image belongs.

***

### height

> `readonly` **height**: `number`

Defined in: [packages/pdf/src/api/pdf-image.ts:36](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L36)

The height of this image in pixels.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/pdf-image.ts:27](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L27)

The unique reference assigned to this image within the document.

***

### width

> `readonly` **width**: `number`

Defined in: [packages/pdf/src/api/pdf-image.ts:33](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L33)

The width of this image in pixels.

## Accessors

### embedder

#### Get Signature

> **get** **embedder**(): `ImageEmbedder` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-image.ts:42](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L42)

##### Deprecated

Retained for backwards compatibility checks.

##### Returns

`ImageEmbedder` \| `undefined`

## Methods

### embed()

> **embed**(): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-image.ts:132](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L132)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFDocument.save]] and [[PDFDocument.saveAsBase64]] methods will
> automatically ensure all images get embedded.

Embed this image in its document.

#### Returns

`Promise`\<`void`\>

Resolves when the embedding is complete.

#### Implementation of

[`Embeddable`](../wiki/@chr33s.pdf.Interface.Embeddable).[`embed`](../wiki/@chr33s.pdf.Interface.Embeddable#embed)

***

### scale()

> **scale**(`factor`): `object`

Defined in: [packages/pdf/src/api/pdf-image.ts:78](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L78)

Compute the width and height of this image after being scaled by the
given `factor`. For example:
```js
image.width  // => 500
image.height // => 250

const scaled = image.scale(0.5)
scaled.width  // => 250
scaled.height // => 125
```
This operation is often useful before drawing an image with
[[PDFPage.drawImage]] to compute the `width` and `height` options.

#### Parameters

##### factor

`number`

The factor by which this image should be scaled.

#### Returns

`object`

The width and height of the image after being scaled.

##### height

> **height**: `number`

##### width

> **width**: `number`

***

### scaleToFit()

> **scaleToFit**(`width`, `height`): `object`

Defined in: [packages/pdf/src/api/pdf-image.ts:101](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L101)

Get the width and height of this image after scaling it as large as
possible while maintaining its aspect ratio and not exceeding the
specified `width` and `height`. For example:
```
image.width  // => 500
image.height // => 250

const scaled = image.scaleToFit(750, 1000)
scaled.width  // => 750
scaled.height // => 375
```
The `width` and `height` parameters can also be thought of as the width
and height of a box that the scaled image must fit within.

#### Parameters

##### width

`number`

The bounding box's width.

##### height

`number`

The bounding box's height.

#### Returns

`object`

The width and height of the image after being scaled.

##### height

> **height**: `number`

##### width

> **width**: `number`

***

### size()

> **size**(): `object`

Defined in: [packages/pdf/src/api/pdf-image.ts:119](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L119)

Get the width and height of this image. For example:
```js
const { width, height } = image.size()
```

#### Returns

`object`

The width and height of the image.

##### height

> **height**: `number`

##### width

> **width**: `number`

***

### of()

> `static` **of**(`ref`, `doc`, `embedder`): `PDFImage`

Defined in: [packages/pdf/src/api/pdf-image.ts:23](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/pdf-image.ts#L23)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.embedPng]] and [[PDFDocument.embedJpg]]
> methods, which will create instances of [[PDFImage]] for you.

Create an instance of [[PDFImage]] from an existing ref and embedder

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The unique reference for this image.

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

The document to which the image will belong.

##### embedder

`ImageEmbedder`

The embedder that will be used to embed the image.

#### Returns

`PDFImage`
