[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFPage

# Class: PDFPage

Defined in: [packages/pdf/src/api/pdf-page.ts:66](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L66)

Represents a single page of a [[PDFDocument]].

## Properties

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

Defined in: [packages/pdf/src/api/pdf-page.ts:101](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L101)

The document to which this page belongs.

***

### node

> `readonly` **node**: [`PDFPageLeaf`](../wiki/@chr33s.pdf..Class.PDFPageLeaf)

Defined in: [packages/pdf/src/api/pdf-page.ts:95](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L95)

The low-level PDFDictionary wrapped by this page.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/api/pdf-page.ts:98](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L98)

The unique reference assigned to this page within the document.

## Methods

### drawCircle()

> **drawCircle**(`options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1442](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1442)

Draw a circle on this page. For example:
```js
import { grayscale, rgb } from 'pdf'

page.drawCircle({
  x: 200,
  y: 150,
  size: 100,
  borderWidth: 5,
  borderColor: grayscale(0.5),
  color: rgb(0.75, 0.2, 0.2),
  opacity: 0.5,
  borderOpacity: 0.75,
})
```

#### Parameters

##### options

[`PDFPageDrawCircleOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawCircleOptions) = `{}`

#### Returns

`void`

***

### drawEllipse()

> **drawEllipse**(`options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1379](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1379)

Draw an ellipse on this page. For example:
```js
import { grayscale, rgb } from 'pdf'

page.drawEllipse({
  x: 200,
  y: 75,
  xScale: 100,
  yScale: 50,
  borderWidth: 5,
  borderColor: grayscale(0.5),
  color: rgb(0.75, 0.2, 0.2),
  opacity: 0.5,
  borderOpacity: 0.75,
})
```

#### Parameters

##### options

[`PDFPageDrawEllipseOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawEllipseOptions) = `{}`

#### Returns

`void`

***

### drawImage()

> **drawImage**(`image`, `options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1005](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1005)

Draw an image on this page. For example:
```js
import { degrees } from 'pdf'

const jpgUrl = 'https://pdf.js.org/assets/cat-riding-unicorn.jpg'
const jpgImageBytes = await fetch(jpgUrl).then((res) => res.arrayBuffer())

const jpgImage = await pdfDoc.embedJpg(jpgImageBytes)
const jpgDims = jpgImage.scale(0.5)

const page = pdfDoc.addPage()

page.drawImage(jpgImage, {
  x: 25,
  y: 25,
  width: jpgDims.width,
  height: jpgDims.height,
  rotate: degrees(30),
  opacity: 0.75,
})
```

#### Parameters

##### image

[`PDFImage`](../wiki/@chr33s.pdf..Class.PDFImage)

##### options

[`PDFPageDrawImageOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawImageOptions) = `{}`

#### Returns

`void`

***

### drawLine()

> **drawLine**(`options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1220](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1220)

Draw a line on this page. For example:
```js
import { rgb } from 'pdf'

page.drawLine({
  start: { x: 25, y: 75 },
  end: { x: 125, y: 175 },
  thickness: 2,
  color: rgb(0.75, 0.2, 0.2),
  opacity: 0.75,
})
```

#### Parameters

##### options

[`PDFPageDrawLineOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawLineOptions)

#### Returns

`void`

***

### drawPage()

> **drawPage**(`embeddedPage`, `options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1072](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1072)

Draw an embedded PDF page on this page. For example:
```js
import { degrees } from 'pdf'

const pdfDoc = await PDFDocument.create()
const page = pdfDoc.addPage()

const sourcePdfUrl = 'https://pdf.js.org/assets/with_large_page_count.pdf'
const sourcePdf = await fetch(sourcePdfUrl).then((res) => res.arrayBuffer())

// Embed page 74 from the PDF
const [embeddedPage] = await pdfDoc.embedPdf(sourcePdf, 73)

page.drawPage(embeddedPage, {
  x: 250,
  y: 200,
  xScale: 0.5,
  yScale: 0.5,
  rotate: degrees(30),
  opacity: 0.75,
})
```

The `options` argument accepts both `width`/`height` and `xScale`/`yScale`
as options. Since each of these options defines the size of the drawn page,
if both options are given, `width` and `height` take precedence and the
corresponding scale variants are ignored.

#### Parameters

##### embeddedPage

[`PDFEmbeddedPage`](../wiki/@chr33s.pdf..Class.PDFEmbeddedPage)

##### options

[`PDFPageDrawPageOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawPageOptions) = `{}`

#### Returns

`void`

***

### drawRectangle()

> **drawRectangle**(`options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1282](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1282)

Draw a rectangle on this page. For example:
```js
import { degrees, grayscale, rgb } from 'pdf'

page.drawRectangle({
  x: 25,
  y: 75,
  rx: 5, // This is the border radius
  ry: 5,
  width: 250,
  height: 75,
  rotate: degrees(-15),
  borderWidth: 5,
  borderColor: grayscale(0.5),
  color: rgb(0.75, 0.2, 0.2),
  opacity: 0.5,
  borderOpacity: 0.75,
})
```

#### Parameters

##### options

[`PDFPageDrawRectangleOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawRectangleOptions) = `{}`

#### Returns

`void`

***

### drawSquare()

> **drawSquare**(`options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1355](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1355)

Draw a square on this page. For example:
```js
import { degrees, grayscale, rgb } from 'pdf'

page.drawSquare({
  x: 25,
  y: 75,
  size: 100,
  rotate: degrees(-15),
  borderWidth: 5,
  borderColor: grayscale(0.5),
  color: rgb(0.75, 0.2, 0.2),
  opacity: 0.5,
  borderOpacity: 0.75,
})
```

#### Parameters

##### options

[`PDFPageDrawSquareOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawSquareOptions) = `{}`

#### Returns

`void`

***

### drawSvg()

> **drawSvg**(`svg`, `options`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-page.ts:1479](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1479)

Draw an SVG on this page. For example:
```js
const svg = '<svg><path d="M 0,20 L 100,160 Q 130,200 150,120 C 190,-40 200,200 300,150 L 400,90"></path></svg>'

// Draw svg
page.drawSvg(svg, { x: 25, y: 75 })
```

If the svg contains images, you must call embedSvg from the document that contains that page first:
```js
const svg = '<svg><image href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVQYV2NgYAAAAAMAAWgmWQ0AAAAASUVORK5CYII="/></svg>'

// Draw svg
const pdfSvg = await pdfDoc.embedSvg(svg)
page.drawSvg(pdfSvg, { x: 25, y: 75 })
```

#### Parameters

##### svg

`string` | [`PDFSvg`](../wiki/@chr33s.pdf..Class.PDFSvg)

##### options

[`PDFPageDrawSVGElementOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawSVGElementOptions) = `{}`

#### Returns

`Promise`\<`void`\>

***

### drawSvgPath()

> **drawSvgPath**(`path`, `options`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:1158](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1158)

Draw an SVG path on this page. For example:
```js
import { rgb } from 'pdf'

const svgPath = 'M 0,20 L 100,160 Q 130,200 150,120 C 190,-40 200,200 300,150 L 400,90'

// Draw path as black line
page.drawSvgPath(svgPath, { x: 25, y: 75 })

// Change border style and opacity
page.drawSvgPath(svgPath, {
  x: 25,
  y: 275,
  borderColor: rgb(0.5, 0.5, 0.5),
  borderWidth: 2,
  borderOpacity: 0.75,
})

// Set fill color and opacity
page.drawSvgPath(svgPath, {
  x: 25,
  y: 475,
  color: rgb(1.0, 0, 0),
  opacity: 0.75,
})

// Draw 50% of original size
page.drawSvgPath(svgPath, {
  x: 25,
  y: 675,
  scale: 0.5,
})
```

#### Parameters

##### path

`string`

##### options

[`PDFPageDrawSVGOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawSVGOptions) = `{}`

#### Returns

`void`

***

### drawText()

> **drawText**(`text`, `options`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/pdf-page.ts:916](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L916)

Draw one or more lines of text on this page. For example:
```js
import { StandardFonts, rgb } from 'pdf'

const helveticaFont = await pdfDoc.embedFont(StandardFonts.Helvetica)
const timesRomanFont = await pdfDoc.embedFont(StandardFonts.TimesRoman)

const page = pdfDoc.addPage()

page.setFont(helveticaFont)

page.moveTo(5, 200)
page.drawText('The Life of an Egg', { size: 36 })

page.moveDown(36)
page.drawText('An Epic Tale of Woe', { size: 30 })

page.drawText(
  `Humpty Dumpty sat on a wall \n` +
  `Humpty Dumpty had a great fall; \n` +
  `All the king's horses and all the king's men \n` +
  `Couldn't put Humpty together again. \n`,
  {
    x: 25,
    y: 100,
    font: timesRomanFont,
    size: 24,
    color: rgb(1, 0, 0),
    lineHeight: 24,
    opacity: 0.75,
  },
)
```

#### Parameters

##### text

`string`

##### options

[`PDFPageDrawTextOptions`](../wiki/@chr33s.pdf..Interface.PDFPageDrawTextOptions) = `{}`

#### Returns

`Promise`\<`void`\>

***

### getArtBox()

> **getArtBox**(): `object`

Defined in: [packages/pdf/src/api/pdf-page.ts:505](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L505)

Get the rectangle defining this page's ArtBox. For example:
```js
const { x, y, width, height } = page.getArtBox()
```

The ArtBox of a page defines the extent of the page's meaningful content
(including potential white space).

The ArtBox's default value is the page's CropBox.

#### Returns

`object`

An object defining the lower left corner of the ArtBox and its
         width & height.

##### height

> **height**: `number`

##### width

> **width**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### getBleedBox()

> **getBleedBox**(): `object`

Defined in: [packages/pdf/src/api/pdf-page.ts:465](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L465)

Get the rectangle defining this page's BleedBox. For example:
```js
const { x, y, width, height } = page.getBleedBox()
```

The BleedBox of a page defines the region to which the contents of the
page shall be clipped when output in a production environment. This may
include any extra bleed area needed to accommodate the physical
limitations of cutting, folding, and trimming equipment. The actual
printed page may include printing marks that fall outside the BleedBox.

The BleedBox's default value is the page's CropBox.

#### Returns

`object`

An object defining the lower left corner of the BleedBox and its
         width & height.

##### height

> **height**: `number`

##### width

> **width**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### getCropBox()

> **getCropBox**(): `object`

Defined in: [packages/pdf/src/api/pdf-page.ts:443](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L443)

Get the rectangle defining this page's CropBox. For example:
```js
const { x, y, width, height } = page.getCropBox()
```

The CropBox of a page defines the region to which the contents of the page
shall be clipped when displayed or printed. Unlike the other boxes, the
CropBox does not necessarily represent the physical page geometry. It
merely imposes clipping on the page contents.

The CropBox's default value is the page's MediaBox.

#### Returns

`object`

An object defining the lower left corner of the CropBox and its
         width & height.

##### height

> **height**: `number`

##### width

> **width**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### getFont()

> **getFont**(): `Promise`\<\[[`PDFFont`](../wiki/@chr33s.pdf..Class.PDFFont), [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)\]\>

Defined in: [packages/pdf/src/api/pdf-page.ts:1497](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L1497)

#### Returns

`Promise`\<\[[`PDFFont`](../wiki/@chr33s.pdf..Class.PDFFont), [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)\]\>

***

### getHeight()

> **getHeight**(): `number`

Defined in: [packages/pdf/src/api/pdf-page.ts:401](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L401)

Get this page's height. For example:
```js
const height = page.getHeight()
```

This method uses [[PDFPage.getSize]] to obtain the page's size.

#### Returns

`number`

The height of the page.

***

### getMediaBox()

> **getMediaBox**(): `object`

Defined in: [packages/pdf/src/api/pdf-page.ts:422](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L422)

Get the rectangle defining this page's MediaBox. For example:
```js
const { x, y, width, height } = page.getMediaBox()
```

The MediaBox of a page defines the boundaries of the physical medium on
which the page is to be displayed/printed. It may include extended area
surrounding the page content for bleed marks, printing marks, etc...
It may also include areas close to the edges of the medium that cannot be
marked because of physical limitations of the output device. Content
falling outside this boundary may safely be discarded without affecting
the meaning of the PDF file.

#### Returns

`object`

An object defining the lower left corner of the MediaBox and its
         width & height.

##### height

> **height**: `number`

##### width

> **width**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### getPosition()

> **getPosition**(): `object`

Defined in: [packages/pdf/src/api/pdf-page.ts:733](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L733)

Get the default position of this page. For example:
```js
const { x, y } = page.getPosition()
```

#### Returns

`object`

The default position of the page.

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### getRotation()

> **getRotation**(): [`Rotation`](../wiki/@chr33s.pdf..TypeAlias.Rotation)

Defined in: [packages/pdf/src/api/pdf-page.ts:149](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L149)

Get this page's rotation angle in degrees. For example:
```js
const rotationAngle = page.getRotation().angle;
```

#### Returns

[`Rotation`](../wiki/@chr33s.pdf..TypeAlias.Rotation)

The rotation angle of the page in degrees (always a multiple of
         90 degrees).

***

### getSize()

> **getSize**(): `object`

Defined in: [packages/pdf/src/api/pdf-page.ts:372](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L372)

Get this page's width and height. For example:
```js
const { width, height } = page.getSize()
```

This method uses [[PDFPage.getMediaBox]] to obtain the page's
width and height.

#### Returns

`object`

The width and height of the page.

##### height

> **height**: `number`

##### width

> **width**: `number`

***

### getTrimBox()

> **getTrimBox**(): `object`

Defined in: [packages/pdf/src/api/pdf-page.ts:486](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L486)

Get the rectangle defining this page's TrimBox. For example:
```js
const { x, y, width, height } = page.getTrimBox()
```

The TrimBox of a page defines the intended dimensions of the finished
page after trimming. It may be smaller than the MediaBox to allow for
production-related content, such as printing instructions, cut marks, or
color bars.

The TrimBox's default value is the page's CropBox.

#### Returns

`object`

An object defining the lower left corner of the TrimBox and its
         width & height.

##### height

> **height**: `number`

##### width

> **width**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### getWidth()

> **getWidth**(): `number`

Defined in: [packages/pdf/src/api/pdf-page.ts:387](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L387)

Get this page's width. For example:
```js
const width = page.getWidth()
```

This method uses [[PDFPage.getSize]] to obtain the page's size.

#### Returns

`number`

The width of the page.

***

### getX()

> **getX**(): `number`

Defined in: [packages/pdf/src/api/pdf-page.ts:744](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L744)

Get the default x coordinate of this page. For example:
```js
const x = page.getX()
```

#### Returns

`number`

The default x coordinate of the page.

***

### getY()

> **getY**(): `number`

Defined in: [packages/pdf/src/api/pdf-page.ts:755](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L755)

Get the default y coordinate of this page. For example:
```js
const y = page.getY()
```

#### Returns

`number`

The default y coordinate of the page.

***

### moveDown()

> **moveDown**(`yDecrease`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:791](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L791)

Change the default position of this page to be further down the y-axis.
For example:
```js
page.moveTo(50, 50)
page.drawText('I will be drawn at (50, 50)')

page.moveDown(10)
page.drawText('I will be drawn at (50, 40)')
```
                 y-axis should be decreased.

#### Parameters

##### yDecrease

`number`

#### Returns

`void`

***

### moveLeft()

> **moveLeft**(`xDecrease`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:825](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L825)

Change the default position of this page to be further left on the x-axis.
For example:
```js
page.moveTo(50, 50)
page.drawText('I will be drawn at (50, 50)')

page.moveLeft(10)
page.drawText('I will be drawn at (40, 50)')
```
                 x-axis should be decreased.

#### Parameters

##### xDecrease

`number`

#### Returns

`void`

***

### moveRight()

> **moveRight**(`xIncrease`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:842](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L842)

Change the default position of this page to be further right on the y-axis.
For example:
```js
page.moveTo(50, 50)
page.drawText('I will be drawn at (50, 50)')

page.moveRight(10)
page.drawText('I will be drawn at (60, 50)')
```
                 x-axis should be increased.

#### Parameters

##### xIncrease

`number`

#### Returns

`void`

***

### moveTo()

> **moveTo**(`x`, `y`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:772](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L772)

Change the default position of this page. For example:
```js
page.moveTo(0, 0)
page.drawText('I will be drawn at the origin')

page.moveTo(0, 25)
page.drawText('I will be drawn 25 units up')

page.moveTo(25, 25)
page.drawText('I will be drawn 25 units up and 25 units to the right')
```

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### moveUp()

> **moveUp**(`yIncrease`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:808](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L808)

Change the default position of this page to be further up the y-axis.
For example:
```js
page.moveTo(50, 50)
page.drawText('I will be drawn at (50, 50)')

page.moveUp(10)
page.drawText('I will be drawn at (50, 60)')
```
                 y-axis should be increased.

#### Parameters

##### yIncrease

`number`

#### Returns

`void`

***

### pushOperators()

> **pushOperators**(...`operator`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:875](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L875)

Push one or more operators to the end of this page's current content
stream. For example:
```js
import {
  pushGraphicsState,
  moveTo,
  lineTo,
  closePath,
  setFillingColor,
  rgb,
  fill,
  popGraphicsState,
} from 'pdf'

// Draw a green triangle in the lower-left corner of the page
page.pushOperators(
  pushGraphicsState(),
  moveTo(0, 0),
  lineTo(100, 0),
  lineTo(50, 100),
  closePath(),
  setFillingColor(rgb(0.0, 1.0, 0.0)),
  fill(),
  popGraphicsState(),
)
```

#### Parameters

##### operator

...[`PDFOperator`](../wiki/@chr33s.pdf..Class.PDFOperator)[]

#### Returns

`void`

***

### resetPosition()

> **resetPosition**(): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:636](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L636)

Reset the x and y coordinates of this page to `(0, 0)`. This operation is
often useful after calling [[translateContent]]. For example:
```js
// Shift the page's contents up and to the right by 50 units
page.translateContent(50, 50)

// This text will shifted - it will be drawn at (50, 50)
page.drawText('I am shifted')

// Move back to (0, 0)
page.resetPosition()

// This text will not be shifted - it will be drawn at (0, 0)
page.drawText('I am not shifted')
```

#### Returns

`void`

***

### scale()

> **scale**(`x`, `y`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:552](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L552)

Scale the size, content, and annotations of a page.

For example:
```js
page.scale(0.5, 0.5);
```

         (e.g. `0.5` is 50%).
         (e.g. `2.0` is 200%).

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### scaleAnnotations()

> **scaleAnnotations**(`x`, `y`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:606](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L606)

Scale the annotations of a page. This is useful if you want to scale a
page with comments or other annotations.
```js
// Scale the content of the page down by 50% in x and y
page.scaleContent(0.5, 0.5);

// Scale the content of the page down by 50% in x and y
page.scaleAnnotations(0.5, 0.5);
```
See also: [[scaleContent]]
         scaled (e.g. `0.5` is 50%).
         scaled (e.g. `2.0` is 200%).

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### scaleContent()

> **scaleContent**(`x`, `y`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:576](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L576)

Scale the content of a page. This is useful after resizing an existing
page. This scales only the content, not the annotations.

For example:
```js
// Bisect the size of the page
page.setSize(page.getWidth() / 2, page.getHeight() / 2);

// Scale the content of the page down by 50% in x and y
page.scaleContent(0.5, 0.5);
```
See also: [[scaleAnnotations]]
         (e.g. `0.5` is 50%).
         (e.g. `2.0` is 200%).

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### setArtBox()

> **setArtBox**(`x`, `y`, `width`, `height`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:352](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L352)

Set the ArtBox of this page. For example:
```js
const artBox = page.getArtBox()

page.setArtBox(0, 0, 250, 500)
page.setArtBox(artBox.x, artBox.y, 50, 100)
page.setArtBox(15, 5, artBox.width - 50, artBox.height - 100)
```

See [[PDFPage.getArtBox]] for details about what the ArtBox represents.

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### setBleedBox()

> **setBleedBox**(`x`, `y`, `width`, `height`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:308](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L308)

Set the BleedBox of this page. For example:
```js
const bleedBox = page.getBleedBox()

page.setBleedBox(0, 0, 250, 500)
page.setBleedBox(bleedBox.x, bleedBox.y, 50, 100)
page.setBleedBox(15, 5, bleedBox.width - 50, bleedBox.height - 100)
```

See [[PDFPage.getBleedBox]] for details about what the BleedBox represents.

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### setCropBox()

> **setCropBox**(`x`, `y`, `width`, `height`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:286](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L286)

Set the CropBox of this page. For example:
```js
const cropBox = page.getCropBox()

page.setCropBox(0, 0, 250, 500)
page.setCropBox(cropBox.x, cropBox.y, 50, 100)
page.setCropBox(15, 5, cropBox.width - 50, cropBox.height - 100)
```

See [[PDFPage.getCropBox]] for details about what the CropBox represents.

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### setFont()

> **setFont**(`font`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:661](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L661)

Choose a default font for this page. The default font will be used whenever
text is drawn on this page and no font is specified. For example:
```js
import { StandardFonts } from 'pdf'

const timesRomanFont = await pdfDoc.embedFont(StandardFonts.TimesRoman)
const helveticaFont = await pdfDoc.embedFont(StandardFonts.Helvetica)
const courierFont = await pdfDoc.embedFont(StandardFonts.Courier)

const page = pdfDoc.addPage()

page.setFont(helveticaFont)
page.drawText('I will be drawn in Helvetica')

page.setFont(timesRomanFont)
page.drawText('I will be drawn in Courier', { font: courierFont })
```

#### Parameters

##### font

[`PDFFont`](../wiki/@chr33s.pdf..Class.PDFFont)

#### Returns

`void`

***

### setFontColor()

> **setFontColor**(`fontColor`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:701](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L701)

Choose a default font color for this page. The default font color will be
used whenever text is drawn on this page and no font color is specified.
For example:
```js
import { rgb, cmyk, grayscale } from 'pdf'

page.setFontColor(rgb(0.97, 0.02, 0.97))
page.drawText('I will be drawn in pink')

page.setFontColor(cmyk(0.4, 0.7, 0.39, 0.15))
page.drawText('I will be drawn in gray', { color: grayscale(0.5) })
```
                 this page.

#### Parameters

##### fontColor

[`Color`](../wiki/@chr33s.pdf..TypeAlias.Color)

#### Returns

`void`

***

### setFontSize()

> **setFontSize**(`fontSize`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:681](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L681)

Choose a default font size for this page. The default font size will be
used whenever text is drawn on this page and no font size is specified.
For example:
```js
page.setFontSize(12)
page.drawText('I will be drawn in size 12')

page.setFontSize(36)
page.drawText('I will be drawn in size 24', { fontSize: 24 })
```
                page.

#### Parameters

##### fontSize

`number`

#### Returns

`void`

***

### setHeight()

> **setHeight**(`height`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:246](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L246)

Resize this page by increasing or decreasing its height. For example:
```js
page.setHeight(500)
page.setHeight(page.getWidth() + 100)
page.setHeight(page.getWidth() - 100)
```

This method uses [[PDFPage.setSize]] to set the page's height.

#### Parameters

##### height

`number`

#### Returns

`void`

***

### setLineHeight()

> **setLineHeight**(`lineHeight`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:721](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L721)

Choose a default line height for this page. The default line height will be
used whenever text is drawn on this page and no line height is specified.
For example:
```js
page.setLineHeight(12);
page.drawText('These lines will be vertically \n separated by 12 units')

page.setLineHeight(36);
page.drawText('These lines will be vertically \n separated by 24 units', {
  lineHeight: 24
})
```
                  this page.

#### Parameters

##### lineHeight

`number`

#### Returns

`void`

***

### setMediaBox()

> **setMediaBox**(`x`, `y`, `width`, `height`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:264](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L264)

Set the MediaBox of this page. For example:
```js
const mediaBox = page.getMediaBox()

page.setMediaBox(0, 0, 250, 500)
page.setMediaBox(mediaBox.x, mediaBox.y, 50, 100)
page.setMediaBox(15, 5, mediaBox.width - 50, mediaBox.height - 100)
```

See [[PDFPage.getMediaBox]] for details about what the MediaBox represents.

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### setRotation()

> **setRotation**(`angle`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:135](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L135)

Rotate this page by a multiple of 90 degrees. For example:
```js
import { degrees } from 'pdf'

page.setRotation(degrees(-90))
page.setRotation(degrees(0))
page.setRotation(degrees(90))
page.setRotation(degrees(180))
page.setRotation(degrees(270))
```

#### Parameters

##### angle

[`Rotation`](../wiki/@chr33s.pdf..TypeAlias.Rotation)

#### Returns

`void`

***

### setSize()

> **setSize**(`width`, `height`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:188](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L188)

Resize this page by increasing or decreasing its width and height. For
example:
```js
page.setSize(250, 500)
page.setSize(page.getWidth() + 50, page.getHeight() + 100)
page.setSize(page.getWidth() - 50, page.getHeight() - 100)
```

Note that the PDF specification does not allow for pages to have explicit
widths and heights. Instead it defines the "size" of a page in terms of
five rectangles: the MediaBox, CropBox, BleedBox, TrimBox, and ArtBox. As a
result, this method cannot directly change the width and height of a page.
Instead, it works by adjusting these five boxes.

This method performs the following steps:
  1. Set width & height of MediaBox.
  2. Set width & height of CropBox, if it has same dimensions as MediaBox.
  3. Set width & height of BleedBox, if it has same dimensions as MediaBox.
  4. Set width & height of TrimBox, if it has same dimensions as MediaBox.
  5. Set width & height of ArtBox, if it has same dimensions as MediaBox.

This approach works well for most PDF documents as all PDF pages must
have a MediaBox, but relatively few have a CropBox, BleedBox, TrimBox, or
ArtBox. And when they do have these additional boxes, they often have the
same dimensions as the MediaBox. However, if you find this method does not
work for your document, consider setting the boxes directly:
  * [[PDFPage.setMediaBox]]
  * [[PDFPage.setCropBox]]
  * [[PDFPage.setBleedBox]]
  * [[PDFPage.setTrimBox]]
  * [[PDFPage.setArtBox]]

#### Parameters

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### setTrimBox()

> **setTrimBox**(`x`, `y`, `width`, `height`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:330](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L330)

Set the TrimBox of this page. For example:
```js
const trimBox = page.getTrimBox()

page.setTrimBox(0, 0, 250, 500)
page.setTrimBox(trimBox.x, trimBox.y, 50, 100)
page.setTrimBox(15, 5, trimBox.width - 50, trimBox.height - 100)
```

See [[PDFPage.getTrimBox]] for details about what the TrimBox represents.

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

#### Returns

`void`

***

### setWidth()

> **setWidth**(`width`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:230](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L230)

Resize this page by increasing or decreasing its width. For example:
```js
page.setWidth(250)
page.setWidth(page.getWidth() + 50)
page.setWidth(page.getWidth() - 50)
```

This method uses [[PDFPage.setSize]] to set the page's width.

#### Parameters

##### width

`number`

#### Returns

`void`

***

### translateContent()

> **translateContent**(`x`, `y`): `void`

Defined in: [packages/pdf/src/api/pdf-page.ts:525](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L525)

Translate this page's content to a new location on the page. This operation
is often useful after resizing the page with [[setSize]]. For example:
```js
// Add 50 units of whitespace to the top and right of the page
page.setSize(page.getWidth() + 50, page.getHeight() + 50)

// Move the page's content from the lower-left corner of the page
// to the top-right corner.
page.translateContent(50, 50)

// Now there are 50 units of whitespace to the left and bottom of the page
```
See also: [[resetPosition]]

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`void`

***

### create()

> `static` **create**(`doc`): `PDFPage`

Defined in: [packages/pdf/src/api/pdf-page.ts:86](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L86)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.addPage]] and [[PDFDocument.insertPage]]
> methods, which can create instances of [[PDFPage]] for you.

Create an instance of [[PDFPage]].

#### Parameters

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

#### Returns

`PDFPage`

***

### of()

> `static` **of**(`leafNode`, `ref`, `doc`): `PDFPage`

Defined in: [packages/pdf/src/api/pdf-page.ts:75](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/pdf-page.ts#L75)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.addPage]] and [[PDFDocument.insertPage]]
> methods, which can create instances of [[PDFPage]] for you.

Create an instance of [[PDFPage]] from an existing leaf node.

#### Parameters

##### leafNode

[`PDFPageLeaf`](../wiki/@chr33s.pdf..Class.PDFPageLeaf)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

#### Returns

`PDFPage`
