[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / ViewerPreferences

# Class: ViewerPreferences

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:105](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L105)

## Methods

### getCenterWindow()

> **getCenterWindow**(): `boolean`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:246](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L246)

Returns `true` if PDF readers should position the document's window in the
center of the screen.

#### Returns

`boolean`

Whether or not to center the document window.

***

### getDisplayDocTitle()

> **getDisplayDocTitle**(): `boolean`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:257](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L257)

Returns `true` if the window's title bar should display the document
`Title`, taken from the document metadata (see [[PDFDocument.getTitle]]).
Returns `false` if the title bar should instead display the filename of the
PDF file.

#### Returns

`boolean`

Whether to display the document title.

***

### getDuplex()

> **getDuplex**(): [`Duplex`](../wiki/@chr33s.pdf.TypeAlias.Duplex) \| `undefined`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:295](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L295)

Returns the paper handling option that should be used when printing the
file from the print dialog.

#### Returns

[`Duplex`](../wiki/@chr33s.pdf.TypeAlias.Duplex) \| `undefined`

The paper handling option.

***

### getFitWindow()

> **getFitWindow**(): `boolean`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:237](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L237)

Returns `true` if PDF readers should resize the document's window to fit
the size of the first displayed page.

#### Returns

`boolean`

Whether or not the window should be resized to fit.

***

### getHideMenubar()

> **getHideMenubar**(): `boolean`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:218](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L218)

Returns `true` if PDF readers should hide the menu bar when displaying this
document.

#### Returns

`boolean`

Whether or not the menu bar should be hidden.

***

### getHideToolbar()

> **getHideToolbar**(): `boolean`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:209](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L209)

Returns `true` if PDF readers should hide the toolbar menus when displaying
this document.

#### Returns

`boolean`

Whether or not toolbars should be hidden.

***

### getHideWindowUI()

> **getHideWindowUI**(): `boolean`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:228](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L228)

Returns `true` if PDF readers should hide the user interface elements in
the document's window (such as scroll bars and navigation controls),
leaving only the document's contents displayed.

#### Returns

`boolean`

Whether or not user interface elements should be hidden.

***

### getNonFullScreenPageMode()

> **getNonFullScreenPageMode**(): [`NonFullScreenPageMode`](../wiki/@chr33s.pdf.TypeAlias.NonFullScreenPageMode)

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:266](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L266)

Returns the page mode, which tells the PDF reader how to display the
document after exiting full-screen mode.

#### Returns

[`NonFullScreenPageMode`](../wiki/@chr33s.pdf.TypeAlias.NonFullScreenPageMode)

The page mode after exiting full-screen mode.

***

### getNumCopies()

> **getNumCopies**(): `number`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:350](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L350)

Returns the number of copies to be printed when the print dialog is opened
for this document.

#### Returns

`number`

The default number of copies to be printed.

***

### getPickTrayByPDFSize()

> **getPickTrayByPDFSize**(): `boolean` \| `undefined`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:306](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L306)

Returns `true` if the PDF page size should be used to select the input
paper tray.

#### Returns

`boolean` \| `undefined`

Whether or not the PDF page size should be used to select the
         input paper tray.

***

### getPrintPageRange()

> **getPrintPageRange**(): `PageRange`[]

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:327](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L327)

Returns an array of page number ranges, which are the values used to
initialize the print dialog box when the file is printed. Each range
specifies the first (`start`) and last (`end`) pages in a sub-range of
pages to be printed. The first page of the PDF file is denoted by 0.
For example:
```js
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()
const includesPage3 = viewerPrefs
  .getPrintRanges()
  .some(pr => pr.start =< 2 && pr.end >= 2)
if (includesPage3) console.log('printRange includes page 3')
```

#### Returns

`PageRange`[]

An array of objects, each with the properties `start` and `end`,
         denoting page indices. If not, specified an empty array is
         returned.

***

### getPrintScaling()

> **getPrintScaling**(): [`PrintScaling`](../wiki/@chr33s.pdf.TypeAlias.PrintScaling)

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:285](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L285)

Returns the page scaling option that the PDF reader should select when the
print dialog is displayed.

#### Returns

[`PrintScaling`](../wiki/@chr33s.pdf.TypeAlias.PrintScaling)

The page scaling option.

***

### getReadingDirection()

> **getReadingDirection**(): [`ReadingDirection`](../wiki/@chr33s.pdf.TypeAlias.ReadingDirection)

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:275](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L275)

Returns the predominant reading order for text.

#### Returns

[`ReadingDirection`](../wiki/@chr33s.pdf.TypeAlias.ReadingDirection)

The text reading order.

***

### lookupBool()

> `protected` **lookupBool**(`key`): [`PDFBool`](../wiki/@chr33s.pdf.Class.PDFBool) \| `undefined`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:123](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L123)

#### Parameters

##### key

`BoolViewerPrefKey`

#### Returns

[`PDFBool`](../wiki/@chr33s.pdf.Class.PDFBool) \| `undefined`

***

### lookupName()

> `protected` **lookupName**(`key`): [`PDFName`](../wiki/@chr33s.pdf.Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:129](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L129)

#### Parameters

##### key

`NameViewerPrefKey`

#### Returns

[`PDFName`](../wiki/@chr33s.pdf.Class.PDFName) \| `undefined`

***

### setCenterWindow()

> **setCenterWindow**(`centerWindow`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:400](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L400)

Choose whether the PDF reader should position the document's window in the
center of the screen.

#### Parameters

##### centerWindow

`boolean`

`true` if the window should be centered.

#### Returns

`void`

***

### setDisplayDocTitle()

> **setDisplayDocTitle**(`displayTitle`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:411](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L411)

Choose whether the window's title bar should display the document `Title`
taken from the document metadata (see [[PDFDocument.setTitle]]). If
`false`, the title bar should instead display the PDF filename.

#### Parameters

##### displayTitle

`boolean`

`true` if the document title should be displayed.

#### Returns

`void`

***

### setDuplex()

> **setDuplex**(`duplex`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:504](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L504)

Choose the paper handling option that should be selected by default in the
print dialog.

For example:
```js
import { PDFDocument, Duplex } from 'pdf'

const pdfDoc = await PDFDocument.create()
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()
viewerPrefs.setDuplex(Duplex.DuplexFlipShortEdge)
```

#### Parameters

##### duplex

[`Duplex`](../wiki/@chr33s.pdf.TypeAlias.Duplex)

The double or single sided printing option.

#### Returns

`void`

***

### setFitWindow()

> **setFitWindow**(`fitWindow`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:390](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L390)

Choose whether the PDF reader should resize the document's window to fit
the size of the first displayed page.

#### Parameters

##### fitWindow

`boolean`

`true` if the window should be resized.

#### Returns

`void`

***

### setHideMenubar()

> **setHideMenubar**(`hideMenubar`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:369](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L369)

Choose whether the PDF reader's menu bar should be hidden while the
document is active.

#### Parameters

##### hideMenubar

`boolean`

`true` if the menu bar should be hidden.

#### Returns

`void`

***

### setHideToolbar()

> **setHideToolbar**(`hideToolbar`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:359](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L359)

Choose whether the PDF reader's toolbars should be hidden while the
document is active.

#### Parameters

##### hideToolbar

`boolean`

`true` if the toolbar should be hidden.

#### Returns

`void`

***

### setHideWindowUI()

> **setHideWindowUI**(`hideWindowUI`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:380](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L380)

Choose whether the PDF reader should hide user interface elements in the
document's window (such as scroll bars and navigation controls), leaving
only the document's contents displayed.

#### Parameters

##### hideWindowUI

`boolean`

`true` if the user interface elements should be hidden.

#### Returns

`void`

***

### setNonFullScreenPageMode()

> **setNonFullScreenPageMode**(`nonFullScreenPageMode`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:438](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L438)

Choose how the PDF reader should display the document upon exiting
full-screen mode. This entry is meaningful only if the value of the
`PageMode` entry in the document's [[PDFCatalog]] is `FullScreen`.

For example:
```js
import { PDFDocument, NonFullScreenPageMode, PDFName } from 'pdf'

const pdfDoc = await PDFDocument.create()

// Set the PageMode
pdfDoc.catalog.set(PDFName.of('PageMode'),PDFName.of('FullScreen'))

// Set what happens when full-screen is closed
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()
viewerPrefs.setNonFullScreenPageMode(NonFullScreenPageMode.UseOutlines)
```

#### Parameters

##### nonFullScreenPageMode

[`NonFullScreenPageMode`](../wiki/@chr33s.pdf.TypeAlias.NonFullScreenPageMode)

How the document should be displayed upon
                             exiting full screen mode.

#### Returns

`void`

***

### setNumCopies()

> **setNumCopies**(`numCopies`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:574](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L574)

Choose the default number of copies to be printed when the print dialog is
opened for this file.

#### Parameters

##### numCopies

`number`

The default number of copies.

#### Returns

`void`

***

### setPickTrayByPDFSize()

> **setPickTrayByPDFSize**(`pickTrayByPDFSize`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:523](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L523)

Choose whether the PDF document's page size should be used to select the
input paper tray when printing. This setting influences only the preset
values used to populate the print dialog presented by a PDF reader.

If PickTrayByPDFSize is true, the check box in the print dialog associated
with input paper tray should be checked. This setting has no effect on
operating systems that do not provide the ability to pick the input tray
by size.

#### Parameters

##### pickTrayByPDFSize

`boolean`

`true` if the document's page size should be used
                         to select the input paper tray.

#### Returns

`void`

***

### setPrintPageRange()

> **setPrintPageRange**(`printPageRange`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:554](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L554)

Choose the page numbers used to initialize the print dialog box when the
file is printed. The first page of the PDF file is denoted by 0.

For example:
```js
import { PDFDocument } from 'pdf'

const pdfDoc = await PDFDocument.create()
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()

// We can set the default print range to only the first page
viewerPrefs.setPrintPageRange({ start: 0, end: 0 })

// Or we can supply noncontiguous ranges (e.g. pages 1, 3, and 5-7)
viewerPrefs.setPrintPageRange([
  { start: 0, end: 0 },
  { start: 2, end: 2 },
  { start: 4, end: 6 },
])
```

#### Parameters

##### printPageRange

An object or array of objects, each with the
                      properties `start` and `end`, denoting a range of
                      page indices.

`PageRange` | `PageRange`[]

#### Returns

`void`

***

### setPrintScaling()

> **setPrintScaling**(`printScaling`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:483](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L483)

Choose the page scaling option that should be selected when a print dialog
is displayed for this document.

For example:
```js
import { PDFDocument, PrintScaling } from 'pdf'

const pdfDoc = await PDFDocument.create()
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()
viewerPrefs.setPrintScaling(PrintScaling.None)
```

#### Parameters

##### printScaling

[`PrintScaling`](../wiki/@chr33s.pdf.TypeAlias.PrintScaling)

The print scaling option.

#### Returns

`void`

***

### setReadingDirection()

> **setReadingDirection**(`readingDirection`): `void`

Defined in: [packages/pdf/src/core/interactive/viewer-preferences.ts:462](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/core/interactive/viewer-preferences.ts#L462)

Choose the predominant reading order for text.

This entry has no direct effect on the document's contents or page
numbering, but may be used to determine the relative positioning of pages
when displayed side by side or printed n-up.

For example:
```js
import { PDFDocument, ReadingDirection } from 'pdf'

const pdfDoc = await PDFDocument.create()
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()
viewerPrefs.setReadingDirection(ReadingDirection.R2L)
```

#### Parameters

##### readingDirection

[`ReadingDirection`](../wiki/@chr33s.pdf.TypeAlias.ReadingDirection)

The reading order for text.

#### Returns

`void`
