[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFJavaScript

# Class: PDFJavaScript

Defined in: [packages/pdf/src/api/pdf-java-script.ts:9](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-java-script.ts#L9)

Represents JavaScript that has been embedded in a [[PDFDocument]].

## Implements

- [`Embeddable`](../wiki/@chr33s.pdf..Interface.Embeddable)

## Properties

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

Defined in: [packages/pdf/src/api/pdf-java-script.ts:25](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-java-script.ts#L25)

The document to which this embedded script belongs.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/api/pdf-java-script.ts:22](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-java-script.ts#L22)

The unique reference assigned to this embedded script within the document.

## Methods

### embed()

> **embed**(): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-java-script.ts:45](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-java-script.ts#L45)

> **NOTE:** You probably don't need to call this method directly. The
> [[PDFDocument.save]] and [[PDFDocument.saveAsBase64]] methods will
> automatically ensure all JavaScripts get embedded.

Embed this JavaScript in its document.

#### Returns

`Promise`\<`void`\>

Resolves when the embedding is complete.

#### Implementation of

[`Embeddable`](../wiki/@chr33s.pdf..Interface.Embeddable).[`embed`](../wiki/@chr33s.pdf..Interface.Embeddable#embed)

***

### of()

> `static` **of**(`ref`, `doc`, `embedder`): `PDFJavaScript`

Defined in: [packages/pdf/src/api/pdf-java-script.ts:18](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/pdf-java-script.ts#L18)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.addJavaScript]] method, which will
create instances of [[PDFJavaScript]] for you.

Create an instance of [[PDFJavaScript]] from an existing ref and script

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

##### embedder

`JavaScriptEmbedder`

#### Returns

`PDFJavaScript`
