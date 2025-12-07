[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFDocument

# Class: PDFDocument

Defined in: [packages/pdf/src/api/pdf-document.ts:102](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L102)

Represents a PDF document.

## Properties

### catalog

> `readonly` **catalog**: [`PDFCatalog`](../wiki/@chr33s.pdf.Class.PDFCatalog)

Defined in: [packages/pdf/src/api/pdf-document.ts:222](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L222)

The catalog of this document.

***

### context

> `readonly` **context**: [`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

Defined in: [packages/pdf/src/api/pdf-document.ts:219](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L219)

The low-level context of this document.

***

### defaultWordBreaks

> **defaultWordBreaks**: `string`[]

Defined in: [packages/pdf/src/api/pdf-document.ts:228](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L228)

The default word breaks used in PDFPage.drawText

***

### isEncrypted

> `readonly` **isEncrypted**: `boolean`

Defined in: [packages/pdf/src/api/pdf-document.ts:225](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L225)

Whether or not this document is encrypted.

## Methods

### addJavaScript()

> **addJavaScript**(`name`, `script`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:875](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L875)

Add JavaScript to this document. The supplied `script` is executed when the
document is opened. The `script` can be used to perform some operation
when the document is opened (e.g. logging to the console), or it can be
used to define a function that can be referenced later in a JavaScript
action. For example:
```js
// Show "Hello World!" in the console when the PDF is opened
pdfDoc.addJavaScript(
  'main',
  'console.show(); console.println("Hello World!");'
);

// Define a function named "foo" that can be called in JavaScript Actions
pdfDoc.addJavaScript(
  'foo',
  'function foo() { return "foo"; }'
);
```
See the [JavaScript for Acrobat API Reference](https://www.adobe.com/content/dam/acom/en/devnet/acrobat/pdfs/js_api_reference.pdf)
for details.

#### Parameters

##### name

`string`

The name of the script. Must be unique per document.

##### script

`string`

The JavaScript to execute.

#### Returns

`void`

***

### addPage()

> **addPage**(`page?`): [`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

Defined in: [packages/pdf/src/api/pdf-document.ts:708](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L708)

Add a page to the end of this document. This method accepts three
different value types for the `page` parameter:

| Type               | Behavior                                                                            |
| ------------------ | ----------------------------------------------------------------------------------- |
| `undefined`        | Create a new page and add it to the end of this document                            |
| `[number, number]` | Create a new page with the given dimensions and add it to the end of this document  |
| `PDFPage`          | Add the existing page to the end of this document                                   |

For example:
```js
// page=undefined
const newPage = pdfDoc.addPage()

// page=[number, number]
import { PageSizes } from 'pdf'
const newPage1 = pdfDoc.addPage(PageSizes.A7)
const newPage2 = pdfDoc.addPage(PageSizes.Letter)
const newPage3 = pdfDoc.addPage([500, 750])

// page=PDFPage
const pdfDoc1 = await PDFDocument.create()
const pdfDoc2 = await PDFDocument.load(...)
const [existingPage] = await pdfDoc1.copyPages(pdfDoc2, [0])
pdfDoc1.addPage(existingPage)
```

#### Parameters

##### page?

Optionally, the desired dimensions or existing page.

\[`number`, `number`\] | [`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

#### Returns

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The newly created (or existing) page.

***

### attach()

> **attach**(`attachment`, `name`, `options`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-document.ts:941](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L941)

Add an attachment to this document. Attachments are visible in the
"Attachments" panel of Adobe Acrobat and some other PDF readers. Any
type of file can be added as an attachment. This includes, but is not
limited to, `.png`, `.jpg`, `.pdf`, `.csv`, `.docx`, and `.xlsx` files.

The input data can be provided in multiple formats:

| Type          | Contents                                                       |
| ------------- | -------------------------------------------------------------- |
| `string`      | A base64 encoded string (or data URI) containing an attachment |
| `Uint8Array`  | The raw bytes of an attachment                                 |
| `ArrayBuffer` | The raw bytes of an attachment                                 |

For example:
```js
// attachment=string
await pdfDoc.attach('/9j/4AAQSkZJRgABAQAAAQABAAD/2wBD...', 'cat-riding-unicorn.jpg', {
  mimeType: 'image/jpeg',
  description: 'Cool cat riding a unicorn! 🦄🐈🕶️',
  creationDate: new Date('2019/12/01'),
  modificationDate: new Date('2020/04/19'),
})
await pdfDoc.attach('data:image/jpeg;base64,/9j/4AAQ...', 'cat-riding-unicorn.jpg', {
  mimeType: 'image/jpeg',
  description: 'Cool cat riding a unicorn! 🦄🐈🕶️',
  creationDate: new Date('2019/12/01'),
  modificationDate: new Date('2020/04/19'),
})

// attachment=Uint8Array
import { readFile } from 'node:fs/promises'
const uint8Array = await readFile('cat-riding-unicorn.jpg')
await pdfDoc.attach(uint8Array, 'cat-riding-unicorn.jpg', {
  mimeType: 'image/jpeg',
  description: 'Cool cat riding a unicorn! 🦄🐈🕶️',
  creationDate: new Date('2019/12/01'),
  modificationDate: new Date('2020/04/19'),
})

// attachment=ArrayBuffer
const url = 'https://pdf.js.org/assets/cat-riding-unicorn.jpg'
const arrayBuffer = await fetch(url).then(res => res.arrayBuffer())
await pdfDoc.attach(arrayBuffer, 'cat-riding-unicorn.jpg', {
  mimeType: 'image/jpeg',
  description: 'Cool cat riding a unicorn! 🦄🐈🕶️',
  creationDate: new Date('2019/12/01'),
  modificationDate: new Date('2020/04/19'),
})
```

#### Parameters

##### attachment

The input data containing the file to be attached.

`string` | `ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

##### name

`string`

The name of the file to be attached.

##### options

[`AttachmentOptions`](../wiki/@chr33s.pdf.Interface.AttachmentOptions) = `{}`

#### Returns

`Promise`\<`void`\>

Resolves when the attachment is complete.

***

### copy()

> **copy**(): `Promise`\<`PDFDocument`\>

Defined in: [packages/pdf/src/api/pdf-document.ts:814](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L814)

Get a copy of this document.

For example:
```js
const srcDoc = await PDFDocument.load(...)
const pdfDoc = await srcDoc.copy()
```

> **NOTE:**  This method won't copy all information over to the new
> document (acroforms, outlines, etc...).

#### Returns

`Promise`\<`PDFDocument`\>

Resolves with a copy this document.

***

### copyPages()

> **copyPages**(`srcDoc`, `indices`): `Promise`\<[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)[]\>

Defined in: [packages/pdf/src/api/pdf-document.ts:786](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L786)

Copy pages from a source document into this document. Allows pages to be
copied between different [[PDFDocument]] instances. For example:
```js
const pdfDoc = await PDFDocument.create()
const srcDoc = await PDFDocument.load(...)

const copiedPages = await pdfDoc.copyPages(srcDoc, [0, 3, 89])
const [firstPage, fourthPage, ninetiethPage] = copiedPages;

pdfDoc.addPage(fourthPage)
pdfDoc.insertPage(0, ninetiethPage)
pdfDoc.addPage(firstPage)
```

#### Parameters

##### srcDoc

`PDFDocument`

The document from which pages should be copied.

##### indices

`number`[]

The indices of the pages that should be copied.

#### Returns

`Promise`\<[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)[]\>

Resolves with an array of pages copied into this document.

***

### detach()

> **detach**(`name`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:1087](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1087)

#### Parameters

##### name

`string`

#### Returns

`void`

***

### embedFont()

> **embedFont**(`font`, `options`): `Promise`\<[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1160](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1160)

Embed a font into this document. The input data can be provided in multiple
formats:

| Type            | Contents                                                |
| --------------- | ------------------------------------------------------- |
| `StandardFonts` | One of the standard 14 fonts                            |
| `string`        | A base64 encoded string (or data URI) containing a font |
| `Uint8Array`    | The raw bytes of a font                                 |
| `ArrayBuffer`   | The raw bytes of a font                                 |

For example:
```js
// font=StandardFonts
import { StandardFonts } from 'pdf'
const font1 = await pdfDoc.embedFont(StandardFonts.Helvetica)

// font=string
const font2 = await pdfDoc.embedFont('AAEAAAAVAQAABABQRFNJRx/upe...')
const font3 = await pdfDoc.embedFont('data:font/opentype;base64,AAEAAA...')

// font=Uint8Array
import { readFile } from 'node:fs/promises'
const fontBytes = await readFile('ubuntu-R.ttf')
const font4 = await pdfDoc.embedFont(fontBytes)

// font=ArrayBuffer
const url = 'https://pdf.js.org/assets/ubuntu/ubuntu-R.ttf'
const ubuntuBytes = await fetch(url).then(res => res.arrayBuffer())
const font5 = await pdfDoc.embedFont(ubuntuBytes)
```
See also: [[registerFontkit]]

#### Parameters

##### font

The input data for a font.

`string` | `ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

##### options

[`EmbedFontOptions`](../wiki/@chr33s.pdf.Interface.EmbedFontOptions) = `{}`

The options to be used when embedding the font.

#### Returns

`Promise`\<[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)\>

Resolves with the embedded font.

***

### embedJpg()

> **embedJpg**(`jpg`): `Promise`\<[`PDFImage`](../wiki/@chr33s.pdf.Class.PDFImage)\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1245](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1245)

Embed a JPEG image into this document. The input data can be provided in
multiple formats:

| Type          | Contents                                                      |
| ------------- | ------------------------------------------------------------- |
| `string`      | A base64 encoded string (or data URI) containing a JPEG image |
| `Uint8Array`  | The raw bytes of a JPEG image                                 |
| `ArrayBuffer` | The raw bytes of a JPEG image                                 |

For example:
```js
// jpg=string
const image1 = await pdfDoc.embedJpg('/9j/4AAQSkZJRgABAQAAAQABAAD/2wBD...')
const image2 = await pdfDoc.embedJpg('data:image/jpeg;base64,/9j/4AAQ...')

// jpg=Uint8Array
import { readFile } from 'node:fs/promises'
const jpgBytes = await readFile('cat-riding-unicorn.jpg')
const image3 = await pdfDoc.embedJpg(jpgBytes)

// jpg=ArrayBuffer
const url = 'https://pdf.js.org/assets/cat-riding-unicorn.jpg'
const arrayBuffer = await fetch(url).then(res => res.arrayBuffer())
const image4 = await pdfDoc.embedJpg(arrayBuffer)
```

#### Parameters

##### jpg

The input data for a JPEG image.

`string` | `ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`Promise`\<[`PDFImage`](../wiki/@chr33s.pdf.Class.PDFImage)\>

Resolves with the embedded image.

***

### embedPage()

> **embedPage**(`page`, `boundingBox?`, `transformationMatrix?`): `Promise`\<[`PDFEmbeddedPage`](../wiki/@chr33s.pdf.Class.PDFEmbeddedPage)\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1387](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1387)

Embed a single PDF page into this document.

For example:
```js
const pdfDoc = await PDFDocument.create()

const sourcePdfUrl = 'https://pdf.js.org/assets/with_large_page_count.pdf'
const sourceBuffer = await fetch(sourcePdfUrl).then((res) => res.arrayBuffer())
const sourcePdfDoc = await PDFDocument.load(sourceBuffer)
const sourcePdfPage = sourcePdfDoc.getPages()[73]

const embeddedPage = await pdfDoc.embedPage(
  sourcePdfPage,

  // Clip a section of the source page so that we only embed part of it
  { left: 100, right: 450, bottom: 330, top: 570 },

  // Translate all drawings of the embedded page by (10, 200) units
  [1, 0, 0, 1, 10, 200],
)
```

#### Parameters

##### page

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The page to be embedded.

##### boundingBox?

[`PageBoundingBox`](../wiki/@chr33s.pdf.Interface.PageBoundingBox)

Optionally, an area of the source page that should be embedded
(defaults to entire page).

##### transformationMatrix?

[`TransformationMatrix`](../wiki/@chr33s.pdf.TypeAlias.TransformationMatrix)

Optionally, a transformation matrix that is always applied to the embedded
page anywhere it is drawn.

#### Returns

`Promise`\<[`PDFEmbeddedPage`](../wiki/@chr33s.pdf.Class.PDFEmbeddedPage)\>

Resolves with the embedded pdf page.

***

### embedPages()

> **embedPages**(`pages`, `boundingBoxes`, `transformationMatrices`): `Promise`\<[`PDFEmbeddedPage`](../wiki/@chr33s.pdf.Class.PDFEmbeddedPage)[]\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1425](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1425)

Embed one or more PDF pages into this document.

For example:
```js
const pdfDoc = await PDFDocument.create()

const sourcePdfUrl = 'https://pdf.js.org/assets/with_large_page_count.pdf'
const sourceBuffer = await fetch(sourcePdfUrl).then((res) => res.arrayBuffer())
const sourcePdfDoc = await PDFDocument.load(sourceBuffer)

const page1 = sourcePdfDoc.getPages()[0]
const page2 = sourcePdfDoc.getPages()[52]
const page3 = sourcePdfDoc.getPages()[73]

const embeddedPages = await pdfDoc.embedPages([page1, page2, page3])
```

#### Parameters

##### pages

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)[]

The pages to be embedded (they must all share the same context).

##### boundingBoxes

([`PageBoundingBox`](../wiki/@chr33s.pdf.Interface.PageBoundingBox) \| `undefined`)[] = `[]`

Optionally, an array of clipping boundaries - one for each page
(defaults to entirety of each page).

##### transformationMatrices

([`TransformationMatrix`](../wiki/@chr33s.pdf.TypeAlias.TransformationMatrix) \| `undefined`)[] = `[]`

Optionally, an array of transformation matrices - one for each page
(each page's transformation will apply anywhere it is drawn).

#### Returns

`Promise`\<[`PDFEmbeddedPage`](../wiki/@chr33s.pdf.Class.PDFEmbeddedPage)[]\>

Resolves with an array of the embedded pdf pages.

***

### embedPdf()

> **embedPdf**(`pdf`, `indices`): `Promise`\<[`PDFEmbeddedPage`](../wiki/@chr33s.pdf.Class.PDFEmbeddedPage)[]\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1341](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1341)

Embed one or more PDF pages into this document.

For example:
```js
const pdfDoc = await PDFDocument.create()

const sourcePdfUrl = 'https://pdf.js.org/assets/with_large_page_count.pdf'
const sourcePdf = await fetch(sourcePdfUrl).then((res) => res.arrayBuffer())

// Embed page 74 of `sourcePdf` into `pdfDoc`
const [embeddedPage] = await pdfDoc.embedPdf(sourcePdf, [73])
```

See [[PDFDocument.load]] for examples of the allowed input data formats.

#### Parameters

##### pdf

The input data containing a PDF document.

`string` | `ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\> | `PDFDocument`

##### indices

`number`[] = `...`

The indices of the pages that should be embedded.

#### Returns

`Promise`\<[`PDFEmbeddedPage`](../wiki/@chr33s.pdf.Class.PDFEmbeddedPage)[]\>

Resolves with an array of the embedded pages.

***

### embedPng()

> **embedPng**(`png`): `Promise`\<[`PDFImage`](../wiki/@chr33s.pdf.Class.PDFImage)\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1285](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1285)

Embed a PNG image into this document. The input data can be provided in
multiple formats:

| Type          | Contents                                                     |
| ------------- | ------------------------------------------------------------ |
| `string`      | A base64 encoded string (or data URI) containing a PNG image |
| `Uint8Array`  | The raw bytes of a PNG image                                 |
| `ArrayBuffer` | The raw bytes of a PNG image                                 |

For example:
```js
// png=string
const image1 = await pdfDoc.embedPng('iVBORw0KGgoAAAANSUhEUgAAAlgAAAF3...')
const image2 = await pdfDoc.embedPng('data:image/png;base64,iVBORw0KGg...')

// png=Uint8Array
import { readFile } from 'node:fs/promises'
const pngBytes = await readFile('small-mario.png')
const image3 = await pdfDoc.embedPng(pngBytes)

// png=ArrayBuffer
const url = 'https://pdf.js.org/assets/small-mario.png'
const arrayBuffer = await fetch(url).then(res => res.arrayBuffer())
const image4 = await pdfDoc.embedPng(arrayBuffer)
```

#### Parameters

##### png

The input data for a PNG image.

`string` | `ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`Promise`\<[`PDFImage`](../wiki/@chr33s.pdf.Class.PDFImage)\>

Resolves with the embedded image.

***

### embedStandardFont()

> **embedStandardFont**(`font`, `customName?`): `Promise`\<[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1200](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1200)

Embed a standard font into this document.
For example:
```js
import { StandardFonts } from 'pdf'
const helveticaFont = await pdfDoc.embedStandardFont(StandardFonts.Helvetica)
```

#### Parameters

##### font

[`StandardFont`](../wiki/@chr33s.pdf.TypeAlias.StandardFont)

The standard font to be embedded.

##### customName?

`string`

The name to be used when embedding the font.

#### Returns

`Promise`\<[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)\>

The embedded font.

***

### embedSvg()

> **embedSvg**(`svg`): `Promise`\<[`PDFSvg`](../wiki/@chr33s.pdf.Class.PDFSvg)\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1295](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1295)

#### Parameters

##### svg

`string`

#### Returns

`Promise`\<[`PDFSvg`](../wiki/@chr33s.pdf.Class.PDFSvg)\>

***

### encrypt()

> **encrypt**(`options`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:1466](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1466)

#### Parameters

##### options

[`SecurityOptions`](../wiki/@chr33s.pdf.Interface.SecurityOptions)

#### Returns

`void`

***

### findPageForAnnotationRef()

> **findPageForAnnotationRef**(`ref`): [`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage) \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:1553](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1553)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

#### Returns

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage) \| `undefined`

***

### flush()

> **flush**(): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1480](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1480)

> **NOTE:** You shouldn't need to call this method directly. The [[save]]
> and [[saveAsBase64]] methods will automatically ensure that all embedded
> assets are flushed before serializing the document.

Flush all embedded fonts, PDF pages, and images to this document's
[[context]].

#### Returns

`Promise`\<`void`\>

Resolves when the flush is complete.

***

### getAttachments()

> **getAttachments**(): `PDFAttachment`[]

Defined in: [packages/pdf/src/api/pdf-document.ts:1080](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1080)

Get all attachments that are embedded in this document.

#### Returns

`PDFAttachment`[]

Array of attachments with name and data

***

### getAuthor()

> **getAuthor**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:336](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L336)

Get this document's author metadata. The author appears in the
"Document Properties" section of most PDF readers. For example:
```js
const author = pdfDoc.getAuthor()
```

#### Returns

`string` \| `undefined`

A string containing the author of this document, if it has one.

***

### getCreationDate()

> **getCreationDate**(): `Date` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:428](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L428)

Get this document's creation date metadata. The creation date appears in
the "Document Properties" section of most PDF readers. For example:
```js
const creationDate = pdfDoc.getCreationDate()
```

#### Returns

`Date` \| `undefined`

A Date containing the creation date of this document,
         if it has one.

***

### getCreator()

> **getCreator**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:381](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L381)

Get this document's creator metadata. The creator appears in the
"Document Properties" section of most PDF readers. For example:
```js
const creator = pdfDoc.getCreator()
```

#### Returns

`string` \| `undefined`

A string containing the creator of this document, if it has one.

***

### getForm()

> **getForm**(): [`PDFForm`](../wiki/@chr33s.pdf.Class.PDFForm)

Defined in: [packages/pdf/src/api/pdf-document.ts:304](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L304)

Get the [[PDFForm]] containing all interactive fields for this document.
For example:
```js
const form = pdfDoc.getForm()
const fields = form.getFields()
fields.forEach(field => {
  const type = field.constructor.name
  const name = field.getName()
  console.log(`${type}: ${name}`)
})
```

#### Returns

[`PDFForm`](../wiki/@chr33s.pdf.Class.PDFForm)

The form for this document.

***

### getKeywords()

> **getKeywords**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:366](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L366)

Get this document's keywords metadata. The keywords appear in the
"Document Properties" section of most PDF readers. For example:
```js
const keywords = pdfDoc.getKeywords()
```

#### Returns

`string` \| `undefined`

A string containing the keywords of this document, if it has any.

***

### getLanguage()

> **getLanguage**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:412](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L412)

Get this document's language metadata. The language appears in the
"Document Properties" section of most PDF readers. For example:
```js
const language = pdfDoc.getLanguage()
```

#### Returns

`string` \| `undefined`

A string containing the RFC 3066 _Language-Tag_ of this document,
         if it has one.

***

### getModificationDate()

> **getModificationDate**(): `Date` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:445](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L445)

Get this document's modification date metadata. The modification date
appears in the "Document Properties" section of most PDF readers.
For example:
```js
const modification = pdfDoc.getModificationDate()
```

#### Returns

`Date` \| `undefined`

A Date containing the modification date of this document,
         if it has one.

***

### getPage()

> **getPage**(`index`): [`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

Defined in: [packages/pdf/src/api/pdf-document.ts:633](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L633)

Get the page rendered at a particular `index` of the document. For example:
```js
pdfDoc.getPage(0)   // The first page of the document
pdfDoc.getPage(2)   // The third page of the document
pdfDoc.getPage(197) // The 198th page of the document
```

#### Parameters

##### index

`number`

#### Returns

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The [[PDFPage]] rendered at the given `index` of the document.

***

### getPageCount()

> **getPageCount**(): `number`

Defined in: [packages/pdf/src/api/pdf-document.ts:603](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L603)

Get the number of pages contained in this document. For example:
```js
const totalPages = pdfDoc.getPageCount()
```

#### Returns

`number`

The number of pages in this document.

***

### getPageIndices()

> **getPageIndices**(): `number`[]

Defined in: [packages/pdf/src/api/pdf-document.ts:654](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L654)

Get an array of indices for all the pages contained in this document. The
array will contain a range of integers from
`0..pdfDoc.getPageCount() - 1`. For example:
```js
const pdfDoc = await PDFDocument.create()
pdfDoc.addPage()
pdfDoc.addPage()
pdfDoc.addPage()

const indices = pdfDoc.getPageIndices()
indices // => [0, 1, 2]
```

#### Returns

`number`[]

An array of indices for all pages contained in this document.

***

### getPages()

> **getPages**(): [`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)[]

Defined in: [packages/pdf/src/api/pdf-document.ts:620](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L620)

Get an array of all the pages contained in this document. The pages are
stored in the array in the same order that they are rendered in the
document. For example:
```js
const pages = pdfDoc.getPages()
pages[0]   // The first page of the document
pages[2]   // The third page of the document
pages[197] // The 198th page of the document
```

#### Returns

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)[]

An array of all the pages contained in this document.

***

### getProducer()

> **getProducer**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:396](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L396)

Get this document's producer metadata. The producer appears in the
"Document Properties" section of most PDF readers. For example:
```js
const producer = pdfDoc.getProducer()
```

#### Returns

`string` \| `undefined`

A string containing the producer of this document, if it has one.

***

### getSubject()

> **getSubject**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:351](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L351)

Get this document's subject metadata. The subject appears in the
"Document Properties" section of most PDF readers. For example:
```js
const subject = pdfDoc.getSubject()
```

#### Returns

`string` \| `undefined`

A string containing the subject of this document, if it has one.

***

### getTitle()

> **getTitle**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/pdf-document.ts:321](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L321)

Get this document's title metadata. The title appears in the
"Document Properties" section of most PDF readers. For example:
```js
const title = pdfDoc.getTitle()
```

#### Returns

`string` \| `undefined`

A string containing the title of this document, if it has one.

***

### insertPage()

> **insertPage**(`index`, `page?`): [`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

Defined in: [packages/pdf/src/api/pdf-document.ts:745](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L745)

Insert a page at a given index within this document. This method accepts
three different value types for the `page` parameter:

| Type               | Behavior                                                                       |
| ------------------ | ------------------------------------------------------------------------------ |
| `undefined`        | Create a new page and insert it into this document                             |
| `[number, number]` | Create a new page with the given dimensions and insert it into this document   |
| `PDFPage`          | Insert the existing page into this document                                    |

For example:
```js
// page=undefined
const newPage = pdfDoc.insertPage(2)

// page=[number, number]
import { PageSizes } from 'pdf'
const newPage1 = pdfDoc.insertPage(2, PageSizes.A7)
const newPage2 = pdfDoc.insertPage(0, PageSizes.Letter)
const newPage3 = pdfDoc.insertPage(198, [500, 750])

// page=PDFPage
const pdfDoc1 = await PDFDocument.create()
const pdfDoc2 = await PDFDocument.load(...)
const [existingPage] = await pdfDoc1.copyPages(pdfDoc2, [0])
pdfDoc1.insertPage(0, existingPage)
```

#### Parameters

##### index

`number`

The index at which the page should be inserted (zero-based).

##### page?

Optionally, the desired dimensions or existing page.

\[`number`, `number`\] | [`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

#### Returns

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The newly created (or existing) page.

***

### registerFontkit()

> **registerFontkit**(`fontkit`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:286](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L286)

Register a fontkit instance. This must be done before custom fonts can
be embedded. See [here](https://github.com/Hopding/pdf/tree/master#fontkit-installation)
for instructions on how to install and register a fontkit instance.

> You do **not** need to call this method to embed standard fonts.

For example:
```js
import { PDFDocument } from 'pdf'
import fontkit from '@chr33s/pdf-fontkit'

const pdfDoc = await PDFDocument.create()
pdfDoc.registerFontkit(fontkit)
```

#### Parameters

##### fontkit

[`Fontkit`](../wiki/@chr33s.pdf-fontkit.Interface.Fontkit)

The fontkit instance to be registered.

#### Returns

`void`

***

### removePage()

> **removePage**(`index`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:669](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L669)

Remove the page at a given index from this document. For example:
```js
pdfDoc.removePage(0)   // Remove the first page of the document
pdfDoc.removePage(2)   // Remove the third page of the document
pdfDoc.removePage(197) // Remove the 198th page of the document
```
Once a page has been removed, it will no longer be rendered at that index
in the document.

#### Parameters

##### index

`number`

The index of the page to be removed.

#### Returns

`void`

***

### save()

> **save**(`options`): `Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1504](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1504)

Serialize this document to an array of bytes making up a PDF file.
For example:
```js
const pdfBytes = await pdfDoc.save()
```

There are a number of things you can do with the serialized document,
depending on the JavaScript environment you're running in:
* Write it to a file in Node or React Native
* Download it as a Blob in the browser
* Render it in an `iframe`

#### Parameters

##### options

[`SaveOptions`](../wiki/@chr33s.pdf.Interface.SaveOptions) = `{}`

The options to be used when saving the document.

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Resolves with the bytes of the serialized document.

***

### saveAsBase64()

> **saveAsBase64**(`options`): `Promise`\<`string`\>

Defined in: [packages/pdf/src/api/pdf-document.ts:1545](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L1545)

Serialize this document to a base64 encoded string or data URI making up a
PDF file. For example:
```js
const base64String = await pdfDoc.saveAsBase64()
base64String // => 'JVBERi0xLjcKJYGBgYEKC...'

const base64DataUri = await pdfDoc.saveAsBase64({ dataUri: true })
base64DataUri // => 'data:application/pdf;base64,JVBERi0xLjcKJYGBgYEKC...'
```

#### Parameters

##### options

[`Base64SaveOptions`](../wiki/@chr33s.pdf.Interface.Base64SaveOptions) = `{}`

The options to be used when saving the document.

#### Returns

`Promise`\<`string`\>

Resolves with a base64 encoded string or data URI of the
         serialized document.

***

### setAuthor()

> **setAuthor**(`author`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:489](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L489)

Set this document's author metadata. The author will appear in the
"Document Properties" section of most PDF readers. For example:
```js
pdfDoc.setAuthor('Humpty Dumpty')
```

#### Parameters

##### author

`string`

The author of this document.

#### Returns

`void`

***

### setCreationDate()

> **setCreationDate**(`creationDate`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:575](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L575)

Set this document's creation date metadata. The creation date will appear
in the "Document Properties" section of most PDF readers. For example:
```js
pdfDoc.setCreationDate(new Date())
```

#### Parameters

##### creationDate

`Date`

The date this document was created.

#### Returns

`void`

***

### setCreator()

> **setCreator**(`creator`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:531](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L531)

Set this document's creator metadata. The creator will appear in the
"Document Properties" section of most PDF readers. For example:
```js
pdfDoc.setCreator('PDF App 9000 🤖')
```

#### Parameters

##### creator

`string`

The creator of this document.

#### Returns

`void`

***

### setKeywords()

> **setKeywords**(`keywords`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:517](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L517)

Set this document's keyword metadata. These keywords will appear in the
"Document Properties" section of most PDF readers. For example:
```js
pdfDoc.setKeywords(['eggs', 'wall', 'fall', 'king', 'horses', 'men'])
```

#### Parameters

##### keywords

`string`[]

An array of keywords associated with this document.

#### Returns

`void`

***

### setLanguage()

> **setLanguage**(`language`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:561](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L561)

Set this document's language metadata. The language will appear in the
"Document Properties" section of some PDF readers. For example:
```js
pdfDoc.setLanguage('en-us')
```

#### Parameters

##### language

`string`

An RFC 3066 _Language-Tag_ denoting the language of this
                document, or an empty string if the language is unknown.

#### Returns

`void`

***

### setModificationDate()

> **setModificationDate**(`modificationDate`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:590](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L590)

Set this document's modification date metadata. The modification date will
appear in the "Document Properties" section of most PDF readers. For
example:
```js
pdfDoc.setModificationDate(new Date())
```

#### Parameters

##### modificationDate

`Date`

The date this document was last modified.

#### Returns

`void`

***

### setProducer()

> **setProducer**(`producer`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:545](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L545)

Set this document's producer metadata. The producer will appear in the
"Document Properties" section of most PDF readers. For example:
```js
pdfDoc.setProducer('PDF App 9000 🤖')
```

#### Parameters

##### producer

`string`

The producer of this document.

#### Returns

`void`

***

### setSubject()

> **setSubject**(`subject`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:503](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L503)

Set this document's subject metadata. The subject will appear in the
"Document Properties" section of most PDF readers. For example:
```js
pdfDoc.setSubject('📘 An Epic Tale of Woe 📖')
```

#### Parameters

##### subject

`string`

The subject of this document.

#### Returns

`void`

***

### setTitle()

> **setTitle**(`title`, `options?`): `void`

Defined in: [packages/pdf/src/api/pdf-document.ts:469](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L469)

Set this document's title metadata. The title will appear in the
"Document Properties" section of most PDF readers. For example:
```js
pdfDoc.setTitle('🥚 The Life of an Egg 🍳')
```

To display the title in the window's title bar, set the
`showInWindowTitleBar` option to `true` (works for _most_ PDF readers).
For example:
```js
pdfDoc.setTitle('🥚 The Life of an Egg 🍳', { showInWindowTitleBar: true })
```

#### Parameters

##### title

`string`

The title of this document.

##### options?

[`SetTitleOptions`](../wiki/@chr33s.pdf.Interface.SetTitleOptions)

The options to be used when setting the title.

#### Returns

`void`

***

### create()

> `static` **create**(`options`): `Promise`\<`PDFDocument`\>

Defined in: [packages/pdf/src/api/pdf-document.ts:206](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L206)

Create a new [[PDFDocument]].

#### Parameters

##### options

[`CreateOptions`](../wiki/@chr33s.pdf.Interface.CreateOptions) = `{}`

#### Returns

`Promise`\<`PDFDocument`\>

Resolves with the newly created document.

***

### load()

> `static` **load**(`pdf`, `options`): `Promise`\<`PDFDocument`\>

Defined in: [packages/pdf/src/api/pdf-document.ts:155](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/pdf-document.ts#L155)

Load an existing [[PDFDocument]]. The input data can be provided in
multiple formats:

| Type          | Contents                                               |
| ------------- | ------------------------------------------------------ |
| `string`      | A base64 encoded string (or data URI) containing a PDF |
| `Uint8Array`  | The raw bytes of a PDF                                 |
| `ArrayBuffer` | The raw bytes of a PDF                                 |

For example:
```js
import { PDFDocument } from 'pdf'

// pdf=string
const base64 =
 'JVBERi0xLjcKJYGBgYEKCjUgMCBvYmoKPDwKL0ZpbHRlciAvRmxhdGVEZWNvZGUKL0xlbm' +
 'd0aCAxMDQKPj4Kc3RyZWFtCniccwrhMlAAwaJ0Ln2P1Jyy1JLM5ERdc0MjCwUjE4WQNC4Q' +
 '6cNlCFZkqGCqYGSqEJLLZWNuYGZiZmbkYuZsZmlmZGRgZmluDCQNzc3NTM2NzdzMXMxMjQ' +
 'ztFEKyuEK0uFxDuAAOERdVCmVuZHN0cmVhbQplbmRvYmoKCjYgMCBvYmoKPDwKL0ZpbHRl' +
 'ciAvRmxhdGVEZWNvZGUKL1R5cGUgL09ialN0bQovTiA0Ci9GaXJzdCAyMAovTGVuZ3RoID' +
 'IxNQo+PgpzdHJlYW0KeJxVj9GqwjAMhu/zFHkBzTo3nCCCiiKIHPEICuJF3cKoSCu2E8/b' +
 '20wPIr1p8v9/8kVhgilmGfawX2CGaVrgcAi0/bsy0lrX7IGWpvJ4iJYEN3gEmrrGBlQwGs' +
 'HHO9VBX1wNrxAqMX87RBD5xpJuddqwd82tjAHxzV1U5LPgy52DKXWnr1Lheg+j/c/pzGVr' +
 'iqV0VlwZPXGPCJjElw/ybkwUmeoWgxesDXGhHJC/D/iikp1Av80ptKU0FdBEe25pPihAM1' +
 'u6ytgaaWfs2Hrz35CJT1+EWmAKZW5kc3RyZWFtCmVuZG9iagoKNyAwIG9iago8PAovU2l6' +
 'ZSA4Ci9Sb290IDIgMCBSCi9GaWx0ZXIgL0ZsYXRlRGVjb2RlCi9UeXBlIC9YUmVmCi9MZW' +
 '5ndGggMzgKL1cgWyAxIDIgMiBdCi9JbmRleCBbIDAgOCBdCj4+CnN0cmVhbQp4nBXEwREA' +
 'EBAEsCwz3vrvRmOOyyOoGhZdutHN2MT55fIAVocD+AplbmRzdHJlYW0KZW5kb2JqCgpzdG' +
 'FydHhyZWYKNTEwCiUlRU9G'

const dataUri = 'data:application/pdf;base64,' + base64

const pdfDoc1 = await PDFDocument.load(base64)
const pdfDoc2 = await PDFDocument.load(dataUri)

// pdf=Uint8Array
import { readFile } from 'node:fs/promises'
const uint8Array = await readFile('with_update_sections.pdf')
const pdfDoc3 = await PDFDocument.load(uint8Array)

// pdf=ArrayBuffer
const url = 'https://pdf.js.org/assets/with_update_sections.pdf'
const arrayBuffer = await fetch(url).then(res => res.arrayBuffer())
const pdfDoc4 = await PDFDocument.load(arrayBuffer)

```

#### Parameters

##### pdf

The input data containing a PDF document.

`string` | `ArrayBuffer` | `Uint8Array`\<`ArrayBufferLike`\>

##### options

[`LoadOptions`](../wiki/@chr33s.pdf.Interface.LoadOptions) = `{}`

The options to be used when loading the document.

#### Returns

`Promise`\<`PDFDocument`\>

Resolves with a document loaded from the input.
