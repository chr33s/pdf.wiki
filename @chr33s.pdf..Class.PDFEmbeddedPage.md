[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFEmbeddedPage

# Class: PDFEmbeddedPage

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:9](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L9)

Represents a PDF page that has been embedded in a [[PDFDocument]].

## Implements

- [`Embeddable`](../wiki/@chr33s.pdf..Interface.Embeddable)

## Properties

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:26](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L26)

The document to which this embedded page belongs.

***

### height

> `readonly` **height**: `number`

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:32](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L32)

The height of this page in pixels.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:23](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L23)

The unique reference assigned to this embedded page within the document.

***

### width

> `readonly` **width**: `number`

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:29](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L29)

The width of this page in pixels.

## Methods

### embed()

> **embed**(): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:90](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L90)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFDocument.save]] and [[PDFDocument.saveAsBase64]] methods will
> automatically ensure all embeddable pages get embedded.

Embed this embeddable page in its document.

#### Returns

`Promise`\<`void`\>

Resolves when the embedding is complete.

#### Implementation of

[`Embeddable`](../wiki/@chr33s.pdf..Interface.Embeddable).[`embed`](../wiki/@chr33s.pdf..Interface.Embeddable#embed)

***

### scale()

> **scale**(`factor`): `object`

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:65](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L65)

Compute the width and height of this page after being scaled by the
given `factor`. For example:
```js
embeddedPage.width  // => 500
embeddedPage.height // => 250

const scaled = embeddedPage.scale(0.5)
scaled.width  // => 250
scaled.height // => 125
```
This operation is often useful before drawing a page with
[[PDFPage.drawPage]] to compute the `width` and `height` options.

#### Parameters

##### factor

`number`

#### Returns

`object`

The width and height of the page after being scaled.

##### height

> **height**: `number`

##### width

> **width**: `number`

***

### size()

> **size**(): `object`

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:77](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L77)

Get the width and height of this page. For example:
```js
const { width, height } = embeddedPage.size()
```

#### Returns

`object`

The width and height of the page.

##### height

> **height**: `number`

##### width

> **width**: `number`

***

### of()

> `static` **of**(`ref`, `doc`, `embedder`): `PDFEmbeddedPage`

Defined in: [packages/pdf/src/api/pdf-embedded-page.ts:19](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/pdf-embedded-page.ts#L19)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.embedPdf]] and
> [[PDFDocument.embedPage]] methods, which will create instances of
> [[PDFEmbeddedPage]] for you.

Create an instance of [[PDFEmbeddedPage]] from an existing ref and embedder

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

##### embedder

[`PDFPageEmbedder`](../wiki/@chr33s.pdf..Class.PDFPageEmbedder)

#### Returns

`PDFEmbeddedPage`
