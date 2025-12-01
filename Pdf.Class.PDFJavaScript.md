[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFJavaScript

# Class: PDFJavaScript

Defined in: [packages/pdf/src/api/pdf-java-script.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/pdf-java-script.ts#L9)

Represents JavaScript that has been embedded in a [[PDFDocument]].

## Implements

- [`Embeddable`](../wiki/Pdf.Interface.Embeddable)

## Properties

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/Pdf.Class.PDFDocument)

Defined in: [packages/pdf/src/api/pdf-java-script.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/pdf-java-script.ts#L28)

The document to which this embedded script belongs.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/pdf-java-script.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/pdf-java-script.ts#L25)

The unique reference assigned to this embedded script within the document.

## Methods

### embed()

> **embed**(): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-java-script.ts:48](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/pdf-java-script.ts#L48)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFDocument.save]] and [[PDFDocument.saveAsBase64]] methods will
> automatically ensure all JavaScripts get embedded.

Embed this JavaScript in its document.

#### Returns

`Promise`\<`void`\>

Resolves when the embedding is complete.

#### Implementation of

[`Embeddable`](../wiki/Pdf.Interface.Embeddable).[`embed`](../wiki/Pdf.Interface.Embeddable#embed)

***

### of()

> `static` **of**(`ref`, `doc`, `embedder`): `PDFJavaScript`

Defined in: [packages/pdf/src/api/pdf-java-script.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/pdf-java-script.ts#L21)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.addJavaScript]] method, which will
create instances of [[PDFJavaScript]] for you.

Create an instance of [[PDFJavaScript]] from an existing ref and script

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

The unique reference for this script.

##### doc

[`PDFDocument`](../wiki/Pdf.Class.PDFDocument)

The document to which the script will belong.

##### embedder

`JavaScriptEmbedder`

The embedder that will be used to embed the script.

#### Returns

`PDFJavaScript`
