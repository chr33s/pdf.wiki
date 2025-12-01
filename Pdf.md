[@chr33s/pdf](../wiki/Home) / @chr33s/pdf

# @chr33s/pdf

This distribution evolves Hopding’s original `pdf` with the SVG work from the Cantoo fork, modern ESM packaging, and up-to-date TypeScript tooling. It lives alongside all supporting dependencies in the `chr33s/pdf` monorepo.

Install with: `npm install @chr33s/pdf`

> This README keeps the upstream documentation where it still applies. Behavioural differences are called out in the monorepo changelog when relevant.

Create and modify PDF documents in any JavaScript environment.   
Designed to work in any modern JavaScript runtime. Tested in Node, Browser, Deno, and React Native environments.

## Table of Contents

- [Features](../wiki/#features)
- [Motivation](../wiki/#motivation)
- [Usage Examples](../wiki/#usage-examples)
  - [Create Document](../wiki/#create-document)
  - [Modify Document](../wiki/#modify-document)
  - [Create Form](../wiki/#create-form)
  - [Fill Form](../wiki/#fill-form)
  - [Flatten Form](../wiki/#flatten-form)
  - [Copy Pages](../wiki/#copy-pages)
  - [Embed PNG and JPEG Images](../wiki/#embed-png-and-jpeg-images)
  - [Embed PDF Pages](../wiki/#embed-pdf-pages)
  - [Embed Font and Measure Text](../wiki/#embed-font-and-measure-text)
  - [Add Attachments](../wiki/#add-attachments)
  - [Extract Attachments](../wiki/#extract-attachments)
  - [Set Document Metadata](../wiki/#set-document-metadata)
  - [Read Document Metadata](../wiki/#read-document-metadata)
  - [Set Viewer Preferences](../wiki/#set-viewer-preferences)
  - [Read Viewer Preferences](../wiki/#read-viewer-preferences)
  - [Draw SVG Paths](../wiki/#draw-svg-paths)
  - [Draw SVG](../wiki/#draw-svg)
- [Deno Usage](../wiki/#deno-usage)
- [Complete Examples](../wiki/#complete-examples)
- [Installation](../wiki/#installation)
- [Documentation](../wiki/#documentation)
- [Fonts and Unicode](../wiki/#fonts-and-unicode)
- [Creating and Filling Forms](../wiki/#creating-and-filling-forms)
- [Limitations](../wiki/#limitations)
- [Help and Discussion](../wiki/#help-and-discussion)
- [Encryption Handling](../wiki/#encryption-handling)
- [Migrating to v1.0.0](../wiki/docs/MIGRATION)
- [Contributing](../wiki/#contributing)
- [Maintainership](../wiki/#maintainership)
- [Tutorials and Cool Stuff](../wiki/#tutorials-and-cool-stuff)
- [Prior Art](../wiki/#prior-art)
- [Git History Rewrite](../wiki/#git-history-rewrite)
- [License](../wiki/#license)

## Features

- Create new PDFs
- Modify existing PDFs
- Create forms
- Fill forms
- Flatten forms
- Add Pages
- Insert Pages
- Remove Pages
- Copy pages between PDFs
- Draw Text
- Draw Images
- Draw PDF Pages
- Draw Vector Graphics
- Draw SVG Paths
- Measure width and height of text
- Embed Fonts (supports UTF-8 and UTF-16 character sets)
- Set document metadata
- Read document metadata
- Set viewer preferences
- Read viewer preferences
- Add attachments
- Extract attachments

## Motivation

`pdf` was created to address the JavaScript ecosystem's lack of robust support for PDF manipulation (especially for PDF _modification_).

Two of `pdf`'s distinguishing features are:

1. Supporting modification (editing) of existing documents.
2. Working in all JavaScript environments - not just in Node or the Browser.

There are [other](../wiki/#prior-art) good open source JavaScript PDF libraries available. However, most of them can only _create_ documents, they cannot _modify_ existing ones. And many of them only work in particular environments.

## Usage Examples

### Create Document

_This example produces [this PDF](../wiki/assets/pdfs/examples/create_document.pdf)._

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/rxwsc8f5/13/)

<!-- prettier-ignore -->
```js
import { PDFDocument, StandardFonts, rgb } from '@chr33s/pdf'

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Embed the Times Roman font
const timesRomanFont = await pdfDoc.embedFont(StandardFonts.TimesRoman)

// Add a blank page to the document
const page = pdfDoc.addPage()

// Get the width and height of the page
const { width, height } = page.getSize()

// Draw a string of text toward the top of the page
const fontSize = 30
page.drawText('Creating PDFs in JavaScript is awesome!', {
  x: 50,
  y: height - 4 * fontSize,
  size: fontSize,
  font: timesRomanFont,
  color: rgb(0, 0.53, 0.71),
})

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Modify Document

_This example produces [this PDF](../wiki/assets/pdfs/examples/modify_document.pdf)_ (when [this PDF](../wiki/assets/pdfs/with_update_sections.pdf) is used for the `existingPdfBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/64zajhge/1/)

<!-- prettier-ignore -->
```js
import { degrees, PDFDocument, rgb, StandardFonts } from '@chr33s/pdf';

// This should be a Uint8Array or ArrayBuffer
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const existingPdfBytes = ...

// Load a PDFDocument from the existing PDF bytes
const pdfDoc = await PDFDocument.load(existingPdfBytes)

// Embed the Helvetica font
const helveticaFont = await pdfDoc.embedFont(StandardFonts.Helvetica)

// Get the first page of the document
const pages = pdfDoc.getPages()
const firstPage = pages[0]

// Get the width and height of the first page
const { width, height } = firstPage.getSize()

// Draw a string of text diagonally across the first page
firstPage.drawText('This text was added with JavaScript!', {
  x: 5,
  y: height / 2 + 300,
  size: 50,
  font: helveticaFont,
  color: rgb(0.95, 0.1, 0.1),
  rotate: degrees(-45),
})

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Create Form

_This example produces [this PDF](../wiki/assets/pdfs/examples/create_form.pdf)._

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/bct7vngL/4/)

> See also [Creating and Filling Forms](../wiki/#creating-and-filling-forms)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Add a blank page to the document
const page = pdfDoc.addPage([550, 750])

// Get the form so we can add fields to it
const form = pdfDoc.getForm()

// Add the superhero text field and description
page.drawText('Enter your favorite superhero:', { x: 50, y: 700, size: 20 })

const superheroField = form.createTextField('favorite.superhero')
superheroField.setText('One Punch Man')
superheroField.addToPage(page, { x: 55, y: 640 })

// Add the rocket radio group, labels, and description
page.drawText('Select your favorite rocket:', { x: 50, y: 600, size: 20 })

page.drawText('Falcon Heavy', { x: 120, y: 560, size: 18 })
page.drawText('Saturn IV', { x: 120, y: 500, size: 18 })
page.drawText('Delta IV Heavy', { x: 340, y: 560, size: 18 })
page.drawText('Space Launch System', { x: 340, y: 500, size: 18 })

const rocketField = form.createRadioGroup('favorite.rocket')
rocketField.addOptionToPage('Falcon Heavy', page, { x: 55, y: 540 })
rocketField.addOptionToPage('Saturn IV', page, { x: 55, y: 480 })
rocketField.addOptionToPage('Delta IV Heavy', page, { x: 275, y: 540 })
rocketField.addOptionToPage('Space Launch System', page, { x: 275, y: 480 })
rocketField.select('Saturn IV')

// Add the gundam check boxes, labels, and description
page.drawText('Select your favorite gundams:', { x: 50, y: 440, size: 20 })

page.drawText('Exia', { x: 120, y: 400, size: 18 })
page.drawText('Kyrios', { x: 120, y: 340, size: 18 })
page.drawText('Virtue', { x: 340, y: 400, size: 18 })
page.drawText('Dynames', { x: 340, y: 340, size: 18 })

const exiaField = form.createCheckBox('gundam.exia')
const kyriosField = form.createCheckBox('gundam.kyrios')
const virtueField = form.createCheckBox('gundam.virtue')
const dynamesField = form.createCheckBox('gundam.dynames')

exiaField.addToPage(page, { x: 55, y: 380 })
kyriosField.addToPage(page, { x: 55, y: 320 })
virtueField.addToPage(page, { x: 275, y: 380 })
dynamesField.addToPage(page, { x: 275, y: 320 })

exiaField.check()
dynamesField.check()

// Add the planet dropdown and description
page.drawText('Select your favorite planet*:', { x: 50, y: 280, size: 20 })

const planetsField = form.createDropdown('favorite.planet')
planetsField.addOptions(['Venus', 'Earth', 'Mars', 'Pluto'])
planetsField.select('Pluto')
planetsField.addToPage(page, { x: 55, y: 220 })

// Add the person option list and description
page.drawText('Select your favorite person:', { x: 50, y: 180, size: 18 })

const personField = form.createOptionList('favorite.person')
personField.addOptions([
  'Julius Caesar',
  'Ada Lovelace',
  'Cleopatra',
  'Aaron Burr',
  'Mark Antony',
])
personField.select('Ada Lovelace')
personField.addToPage(page, { x: 55, y: 70 })

// Just saying...
page.drawText(`* Pluto should be a planet too!`, { x: 15, y: 15, size: 15 })

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Fill Form

_This example produces [this PDF](../wiki/assets/pdfs/examples/fill_form.pdf)_ (when [this PDF](../wiki/assets/pdfs/dod_character.pdf) is used for the `formPdfBytes` variable, [this image](../wiki/assets/images/small_mario.png) is used for the `marioImageBytes` variable, and [this image](../wiki/assets/images/mario_emblem.png) is used for the `emblemImageBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/0mwfqkv6/3/)

> See also [Creating and Filling Forms](../wiki/#creating-and-filling-forms)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// These should be Uint8Arrays or ArrayBuffers
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const formPdfBytes = ...
const marioImageBytes = ...
const emblemImageBytes = ...

// Load a PDF with form fields
const pdfDoc = await PDFDocument.load(formPdfBytes)

// Embed the Mario and emblem images
const marioImage = await pdfDoc.embedPng(marioImageBytes)
const emblemImage = await pdfDoc.embedPng(emblemImageBytes)

// Get the form containing all the fields
const form = pdfDoc.getForm()

// Get all fields in the PDF by their names
const nameField = form.getTextField('CharacterName 2')
const ageField = form.getTextField('Age')
const heightField = form.getTextField('Height')
const weightField = form.getTextField('Weight')
const eyesField = form.getTextField('Eyes')
const skinField = form.getTextField('Skin')
const hairField = form.getTextField('Hair')

const alliesField = form.getTextField('Allies')
const factionField = form.getTextField('FactionName')
const backstoryField = form.getTextField('Backstory')
const traitsField = form.getTextField('Feat+Traits')
const treasureField = form.getTextField('Treasure')

const characterImageField = form.getButton('CHARACTER IMAGE')
const factionImageField = form.getButton('Faction Symbol Image')

// Fill in the basic info fields
nameField.setText('Mario')
ageField.setText('24 years')
heightField.setText(`5' 1"`)
weightField.setText('196 lbs')
eyesField.setText('blue')
skinField.setText('white')
hairField.setText('brown')

// Fill the character image field with our Mario image
characterImageField.setImage(marioImage)

// Fill in the allies field
alliesField.setText(
  [
    `Allies:`,
    `  • Princess Daisy`,
    `  • Princess Peach`,
    `  • Rosalina`,
    `  • Geno`,
    `  • Luigi`,
    `  • Donkey Kong`,
    `  • Yoshi`,
    `  • Diddy Kong`,
    ``,
    `Organizations:`,
    `  • Italian Plumbers Association`,
  ].join('\n'),
)

// Fill in the faction name field
factionField.setText(`Mario's Emblem`)

// Fill the faction image field with our emblem image
factionImageField.setImage(emblemImage)

// Fill in the backstory field
backstoryField.setText(
  `Mario is a fictional character in the Mario video game franchise, owned by Nintendo and created by Japanese video game designer Shigeru Miyamoto. Serving as the company's mascot and the eponymous protagonist of the series, Mario has appeared in over 200 video games since his creation. Depicted as a short, pudgy, Italian plumber who resides in the Mushroom Kingdom, his adventures generally center upon rescuing Princess Peach from the Koopa villain Bowser. His younger brother and sidekick is Luigi.`,
)

// Fill in the traits field
traitsField.setText(
  [
    `Mario can use three basic three power-ups:`,
    `  • the Super Mushroom, which causes Mario to grow larger`,
    `  • the Fire Flower, which allows Mario to throw fireballs`,
    `  • the Starman, which gives Mario temporary invincibility`,
  ].join('\n'),
)

// Fill in the treasure field
treasureField.setText(['• Gold coins', '• Treasure chests'].join('\n'))

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Flatten Form

_This example produces [this PDF](../wiki/assets/pdfs/examples/flatten_form.pdf)_ (when [this PDF](../wiki/assets/pdfs/form_to_flatten.pdf) is used for the `formPdfBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/skevywdz/2/)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// This should be a Uint8Array or ArrayBuffer
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const formPdfBytes = ...

// Load a PDF with form fields
const pdfDoc = await PDFDocument.load(formPdfBytes)

// Get the form containing all the fields
const form = pdfDoc.getForm()

// Fill the form's fields
form.getTextField('Text1').setText('Some Text');

form.getRadioGroup('Group2').select('Choice1');
form.getRadioGroup('Group3').select('Choice3');
form.getRadioGroup('Group4').select('Choice1');

form.getCheckBox('Check Box3').check();
form.getCheckBox('Check Box4').uncheck();

form.getDropdown('Dropdown7').select('Infinity');

form.getOptionList('List Box6').select('Honda');

// Flatten the form's fields
form.flatten();

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Copy Pages

_This example produces [this PDF](../wiki/assets/pdfs/examples/copy_pages.pdf)_ (when [this PDF](../wiki/assets/pdfs/with_update_sections.pdf) is used for the `firstDonorPdfBytes` variable and [this PDF](../wiki/assets/pdfs/with_large_page_count.pdf) is used for the `secondDonorPdfBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/ybank8s9/2/)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// These should be Uint8Arrays or ArrayBuffers
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const firstDonorPdfBytes = ...
const secondDonorPdfBytes = ...

// Load a PDFDocument from each of the existing PDFs
const firstDonorPdfDoc = await PDFDocument.load(firstDonorPdfBytes)
const secondDonorPdfDoc = await PDFDocument.load(secondDonorPdfBytes)

// Copy the 1st page from the first donor document, and
// the 743rd page from the second donor document
const [firstDonorPage] = await pdfDoc.copyPages(firstDonorPdfDoc, [0])
const [secondDonorPage] = await pdfDoc.copyPages(secondDonorPdfDoc, [742])

// Add the first copied page
pdfDoc.addPage(firstDonorPage)

// Insert the second copied page to index 0, so it will be the
// first page in `pdfDoc`
pdfDoc.insertPage(0, secondDonorPage)

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Embed PNG and JPEG Images

_This example produces [this PDF](../wiki/assets/pdfs/examples/embed_png_and_jpeg_images.pdf)_ (when [this image](../wiki/assets/images/cat_riding_unicorn.jpg) is used for the `jpgImageBytes` variable and [this image](../wiki/assets/images/minions_banana_alpha.png) is used for the `pngImageBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/bcya43ju/5/)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// These should be Uint8Arrays or ArrayBuffers
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const jpgImageBytes = ...
const pngImageBytes = ...

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Embed the JPG image bytes and PNG image bytes
const jpgImage = await pdfDoc.embedJpg(jpgImageBytes)
const pngImage = await pdfDoc.embedPng(pngImageBytes)

// Get the width/height of the JPG image scaled down to 25% of its original size
const jpgDims = jpgImage.scale(0.25)

// Get the width/height of the PNG image scaled down to 50% of its original size
const pngDims = pngImage.scale(0.5)

// Add a blank page to the document
const page = pdfDoc.addPage()

// Draw the JPG image in the center of the page
page.drawImage(jpgImage, {
  x: page.getWidth() / 2 - jpgDims.width / 2,
  y: page.getHeight() / 2 - jpgDims.height / 2,
  width: jpgDims.width,
  height: jpgDims.height,
})

// Draw the PNG image near the lower right corner of the JPG image
page.drawImage(pngImage, {
  x: page.getWidth() / 2 - pngDims.width / 2 + 75,
  y: page.getHeight() / 2 - pngDims.height,
  width: pngDims.width,
  height: pngDims.height,
})

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Embed PDF Pages

_This example produces [this PDF](../wiki/assets/pdfs/examples/embed_pdf_pages.pdf)_ (when [this PDF](../wiki/assets/pdfs/american_flag.pdf) is used for the `americanFlagPdfBytes` variable and [this PDF](../wiki/assets/pdfs/us_constitution.pdf) is used for the `usConstitutionPdfBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/Lyb16ocj/13/)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// These should be Uint8Arrays or ArrayBuffers
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const americanFlagPdfBytes = ...
const usConstitutionPdfBytes = ...

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Embed the American flag PDF bytes
const [americanFlag] = await pdfDoc.embedPdf(americanFlagPdfBytes)

// Load the U.S. constitution PDF bytes
const usConstitutionPdf = await PDFDocument.load(usConstitutionPdfBytes)

// Embed the second page of the constitution and clip the preamble
const preamble = await pdfDoc.embedPage(usConstitutionPdf.getPages()[1], {
  left: 55,
  bottom: 485,
  right: 300,
  top: 575,
})

// Get the width/height of the American flag PDF scaled down to 30% of
// its original size
const americanFlagDims = americanFlag.scale(0.3)

// Get the width/height of the preamble clipping scaled up to 225% of
// its original size
const preambleDims = preamble.scale(2.25)

// Add a blank page to the document
const page = pdfDoc.addPage()

// Draw the American flag image in the center top of the page
page.drawPage(americanFlag, {
  ...americanFlagDims,
  x: page.getWidth() / 2 - americanFlagDims.width / 2,
  y: page.getHeight() - americanFlagDims.height - 150,
})

// Draw the preamble clipping in the center bottom of the page
page.drawPage(preamble, {
  ...preambleDims,
  x: page.getWidth() / 2 - preambleDims.width / 2,
  y: page.getHeight() / 2 - preambleDims.height / 2 - 50,
})

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Embed Font and Measure Text

`pdf` relies on a sister module to support embedding custom fonts: [`@chr33s/fontkit`](https://www.npmjs.com/package/@chr33s/fontkit). You must add the `@chr33s/fontkit` module to your project and register it using `pdfDoc.registerFontkit(...)` before embedding custom fonts.

> **[See below for detailed installation instructions on installing `@chr33s/fontkit` as a NPM module.](../wiki/#fontkit-installation)**

_This example produces [this PDF](../wiki/assets/pdfs/examples/embed_font_and_measure_text.pdf)_ (when [this font](../wiki/assets/fonts/ubuntu/Ubuntu-R.ttf) is used for the `fontBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/rgu6ca59/2/)

<!-- prettier-ignore -->
```js
import { PDFDocument, rgb } from '@chr33s/pdf'
import fontkit from '@chr33s/fontkit'

// This should be a Uint8Array or ArrayBuffer
// This data can be obtained in a number of different ways
// If you're running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const fontBytes = ...

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Register the `fontkit` instance
pdfDoc.registerFontkit(fontkit)

// Embed our custom font in the document
const customFont = await pdfDoc.embedFont(fontBytes)

// Add a blank page to the document
const page = pdfDoc.addPage()

// Create a string of text and measure its width and height in our custom font
const text = 'This is text in an embedded font!'
const textSize = 35
const textWidth = customFont.widthOfTextAtSize(text, textSize)
const textHeight = customFont.heightAtSize(textSize)

// Draw the string of text on the page
page.drawText(text, {
  x: 40,
  y: 450,
  size: textSize,
  font: customFont,
  color: rgb(0, 0.53, 0.71),
})

// Draw a box around the string of text
page.drawRectangle({
  x: 40,
  y: 450,
  width: textWidth,
  height: textHeight,
  borderColor: rgb(1, 0, 0),
  borderWidth: 1.5,
})

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Add Attachments

_This example produces [this PDF](../wiki/assets/pdfs/examples/add_attachments.pdf)_ (when [this image](../wiki/assets/images/cat_riding_unicorn.jpg) is used for the `jpgAttachmentBytes` variable and [this PDF](../wiki/assets/pdfs/us_constitution.pdf) is used for the `pdfAttachmentBytes` variable).

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/9snL63wj/5/)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// These should be Uint8Arrays or ArrayBuffers
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const jpgAttachmentBytes = ...
const pdfAttachmentBytes = ...

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Add the JPG attachment
await pdfDoc.attach(jpgAttachmentBytes, 'cat_riding_unicorn.jpg', {
  mimeType: 'image/jpeg',
  description: 'Cool cat riding a unicorn! 🦄🐈🕶️',
  creationDate: new Date('2019/12/01'),
  modificationDate: new Date('2020/04/19'),
})

// Add the PDF attachment
await pdfDoc.attach(pdfAttachmentBytes, 'us_constitution.pdf', {
  mimeType: 'application/pdf',
  description: 'Constitution of the United States 🇺🇸🦅',
  creationDate: new Date('1787/09/17'),
  modificationDate: new Date('1992/05/07'),
})

// Add a page with some text
const page = pdfDoc.addPage();
page.drawText('This PDF has two attachments', { x: 135, y: 415 })

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Extract Attachments

If you load a PDF that has `cars.csv` as an attachment, you can use the
following to extract the attachments:

<!-- prettier-ignore -->
```js
import { writeFile } from 'node:fs/promises'

const pdfDoc = await PDFDocument.load(...)
const attachments = pdfDoc.getAttachments()
const csv = attachments.find(({ name }) => name === 'cars.csv')
await writeFile(csv.name, csv.data)
```

> NOTE: The method also finds attachments added after the last call to
> `save()`.

### Set Document Metadata

_This example produces [this PDF](../wiki/assets/pdfs/examples/set_document_metadata.pdf)_.

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/vcwmfnbe/2/)

<!-- prettier-ignore -->
```js
import { PDFDocument, StandardFonts } from '@chr33s/pdf'

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Embed the Times Roman font
const timesRomanFont = await pdfDoc.embedFont(StandardFonts.TimesRoman)

// Add a page and draw some text on it
const page = pdfDoc.addPage([500, 600])
page.setFont(timesRomanFont)
page.drawText('The Life of an Egg', { x: 60, y: 500, size: 50 })
page.drawText('An Epic Tale of Woe', { x: 125, y: 460, size: 25 })

// Set all available metadata fields on the PDFDocument. Note that these fields
// are visible in the "Document Properties" section of most PDF readers.
pdfDoc.setTitle('🥚 The Life of an Egg 🍳')
pdfDoc.setAuthor('Humpty Dumpty')
pdfDoc.setSubject('📘 An Epic Tale of Woe 📖')
pdfDoc.setKeywords(['eggs', 'wall', 'fall', 'king', 'horses', 'men'])
pdfDoc.setProducer('PDF App 9000 🤖')
pdfDoc.setCreator('pdf (https://github.com/chr33s/pdf)')
pdfDoc.setCreationDate(new Date('2018-06-24T01:58:37.228Z'))
pdfDoc.setModificationDate(new Date('2019-12-21T07:00:11.000Z'))

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Read Document Metadata

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/eg8rfz3k/16/)

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// This should be a Uint8Array or ArrayBuffer
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const existingPdfBytes = ...

// Load a PDFDocument without updating its existing metadata
const pdfDoc = await PDFDocument.load(existingPdfBytes, {
  updateMetadata: false
})

// Print all available metadata fields
console.log('Title:', pdfDoc.getTitle())
console.log('Author:', pdfDoc.getAuthor())
console.log('Subject:', pdfDoc.getSubject())
console.log('Creator:', pdfDoc.getCreator())
console.log('Keywords:', pdfDoc.getKeywords())
console.log('Producer:', pdfDoc.getProducer())
console.log('Creation Date:', pdfDoc.getCreationDate())
console.log('Modification Date:', pdfDoc.getModificationDate())
```

This script outputs the following (_when [this PDF](../wiki/assets/pdfs/with_cropbox.pdf) is used for the `existingPdfBytes` variable_):

```
Title: Microsoft Word - Basic Curriculum Vitae example.doc
Author: Administrator
Subject: undefined
Creator: PScript5.dll Version 5.2
Keywords: undefined
Producer: Acrobat Distiller 8.1.0 (Windows)
Creation Date: 2010-07-29T14:26:00.000Z
Modification Date: 2010-07-29T14:26:00.000Z
```

### Set Viewer Preferences

<!-- prettier-ignore -->
```js
import {
  PDFDocument,
  StandardFonts,
  NonFullScreenPageMode,
  ReadingDirection,
  PrintScaling,
  Duplex,
  PDFName,
} from '@chr33s/pdf'

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Embed the Times Roman font
const timesRomanFont = await pdfDoc.embedFont(StandardFonts.TimesRoman)

// Add a page and draw some text on it
const page = pdfDoc.addPage([500, 600])
page.setFont(timesRomanFont)
page.drawText('The Life of an Egg', { x: 60, y: 500, size: 50 })
page.drawText('An Epic Tale of Woe', { x: 125, y: 460, size: 25 })

// Set all available viewer preferences on the PDFDocument:
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()
viewerPrefs.setHideToolbar(true)
viewerPrefs.setHideMenubar(true)
viewerPrefs.setHideWindowUI(true)
viewerPrefs.setFitWindow(true)
viewerPrefs.setCenterWindow(true)
viewerPrefs.setDisplayDocTitle(true)

// Set the PageMode (otherwise setting NonFullScreenPageMode has no meaning)
pdfDoc.catalog.set(PDFName.of('PageMode'), PDFName.of('FullScreen'))

// Set what happens when fullScreen is closed
viewerPrefs.setNonFullScreenPageMode(NonFullScreenPageMode.UseOutlines)

viewerPrefs.setReadingDirection(ReadingDirection.L2R)
viewerPrefs.setPrintScaling(PrintScaling.None)
viewerPrefs.setDuplex(Duplex.DuplexFlipLongEdge)
viewerPrefs.setPickTrayByPDFSize(true)

// We can set the default print range to only the first page
viewerPrefs.setPrintPageRange({ start: 0, end: 0 })

// Or we can supply noncontiguous ranges (e.g. pages 1, 3, and 5-7)
viewerPrefs.setPrintPageRange([
  { start: 0, end: 0 },
  { start: 2, end: 2 },
  { start: 4, end: 6 },
])

viewerPrefs.setNumCopies(2)

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Read Viewer Preferences

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'

// This should be a Uint8Array or ArrayBuffer
// This data can be obtained in a number of different ways
// If your running in a Node environment, you could use fs.readFile()
// In the browser, you could make a fetch() call and use res.arrayBuffer()
const existingPdfBytes = ...

// Load a PDFDocument without updating its existing metadata
const pdfDoc = await PDFDocument.load(existingPdfBytes)
const viewerPrefs = pdfDoc.catalog.getOrCreateViewerPreferences()

// Print all available viewer preference fields
console.log('HideToolbar:', viewerPrefs.getHideToolbar())
console.log('HideMenubar:', viewerPrefs.getHideMenubar())
console.log('HideWindowUI:', viewerPrefs.getHideWindowUI())
console.log('FitWindow:', viewerPrefs.getFitWindow())
console.log('CenterWindow:', viewerPrefs.getCenterWindow())
console.log('DisplayDocTitle:', viewerPrefs.getDisplayDocTitle())
console.log('NonFullScreenPageMode:', viewerPrefs.getNonFullScreenPageMode())
console.log('ReadingDirection:', viewerPrefs.getReadingDirection())
console.log('PrintScaling:', viewerPrefs.getPrintScaling())
console.log('Duplex:', viewerPrefs.getDuplex())
console.log('PickTrayByPDFSize:', viewerPrefs.getPickTrayByPDFSize())
console.log('PrintPageRange:', viewerPrefs.getPrintPageRange())
console.log('NumCopies:', viewerPrefs.getNumCopies())
```

This script outputs the following (_when [this PDF](../wiki/assets/pdfs/with_viewer_prefs.pdf) is used for the `existingPdfBytes` variable_):

```
HideToolbar: true
HideMenubar: true
HideWindowUI: false
FitWindow: true
CenterWindow: true
DisplayDocTitle: true
NonFullScreenPageMode: UseNone
ReadingDirection: R2L
PrintScaling: None
Duplex: DuplexFlipLongEdge
PickTrayByPDFSize: true
PrintPageRange: [ { start: 1, end: 1 }, { start: 3, end: 4 } ]
NumCopies: 2
```

### Draw SVG Paths

_This example produces [this PDF](../wiki/assets/pdfs/examples/draw_svg_paths.pdf)_.

[Try the JSFiddle demo](https://jsfiddle.net/Hopding/bwaomr9h/2/)

<!-- prettier-ignore -->
```js
import { PDFDocument, rgb } from '@chr33s/pdf'

// SVG path for a wavy line
const svgPath =
  'M 0,20 L 100,160 Q 130,200 150,120 C 190,-40 200,200 300,150 L 400,90'

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create()

// Add a blank page to the document
const page = pdfDoc.addPage()
page.moveTo(100, page.getHeight() - 5)

// Draw the SVG path as a black line
page.moveDown(25)
page.drawSvgPath(svgPath)

// Draw the SVG path as a thick green line
page.moveDown(200)
page.drawSvgPath(svgPath, { borderColor: rgb(0, 1, 0), borderWidth: 5 })

// Draw the SVG path and fill it with red
page.moveDown(200)
page.drawSvgPath(svgPath, { color: rgb(1, 0, 0) })

// Draw the SVG path at 50% of its original size
page.moveDown(200)
page.drawSvgPath(svgPath, { scale: 0.5 })

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save()

// For example, `pdfBytes` can be:
//   • Written to a file in Node
//   • Downloaded from the browser
//   • Rendered in an <iframe>
```

### Draw SVG

```js
import { PDFDocument, rgb } from '@chr33s/pdf';

// SVG of a square inside a square
const svg = `<svg width="100" height="100">
  <rect y="0" x="0" width="100" height="100" fill="none" stroke="black"/>
  <rect y="25" x="25" width="50" height="50" fill="black"/>
</svg>`;
const svg2 =
  '<svg><image href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVQYV2NgYAAAAAMAAWgmWQ0AAAAASUVORK5CYII="/></svg>';

// Create a new PDFDocument
const pdfDoc = await PDFDocument.create();

// Add a blank page to the document
const page = pdfDoc.addPage();

// drawSvg can accept the svg as a string, as long as there are no images in it
page.moveTo(100, 10);
page.drawSvg(svg);

// If the svg has images, or if you don't know if it does, you should call embedSVG first
page.moveTo(200, 10);
const pdfSvg = await pdfDoc.embedSvg(svg2);
page.drawSvg(pdfSvg);

// Serialize the PDFDocument to bytes (a Uint8Array)
const pdfBytes = await pdfDoc.save();
```

## Deno Usage

`pdf` fully supports the exciting new [Deno](https://deno.land/) runtime! All of the [usage examples](../wiki/#usage-examples) work in Deno. The only thing you need to do is change the imports for `pdf` and `@chr33s/fontkit` to use the [Skypack](https://www.skypack.dev/) CDN, because Deno requires all modules to be referenced via URLs.

> **See also [How to Create and Modify PDF Files in Deno With pdf](https://medium.com/swlh/how-to-create-and-modify-pdf-files-in-deno-ffaad7099b0?source=friends_link&sk=3da183bb776d059df428eaea52102f19)**

### Creating a Document with Deno

Below is the [**create document**](../wiki/#create-document) example modified for Deno:

```js
import {
  PDFDocument,
  StandardFonts,
  rgb,
} from 'jsr:@chr33s/pdf@?dts';

const pdfDoc = await PDFDocument.create();
const timesRomanFont = await pdfDoc.embedFont(StandardFonts.TimesRoman);

const page = pdfDoc.addPage();
const { width, height } = page.getSize();
const fontSize = 30;
page.drawText('Creating PDFs in JavaScript is awesome!', {
  x: 50,
  y: height - 4 * fontSize,
  size: fontSize,
  font: timesRomanFont,
  color: rgb(0, 0.53, 0.71),
});

const pdfBytes = await pdfDoc.save();

await Deno.writeFile('out.pdf', pdfBytes);
```

If you save this script as `create-document.ts`, you can execute it using Deno with the following command:

```
deno run --allow-write create-document.ts
```

The resulting `out.pdf` file will look like [this PDF](../wiki/assets/pdfs/examples/create_document.pdf).

### Embedding a Font with Deno

Here's a slightly more complicated example demonstrating how to embed a font and measure text in Deno:

```js
import {
  degrees,
  PDFDocument,
  rgb,
  StandardFonts,
} from 'jsr:@chr33s/pdf@?dts';
import fontkit from 'jsr:@chr33s/fontkit@?dts';

const url = 'https://pdf.js.org/assets/ubuntu/Ubuntu-R.ttf';
const fontBytes = await fetch(url).then((res) => res.arrayBuffer());

const pdfDoc = await PDFDocument.create();

pdfDoc.registerFontkit(fontkit);
const customFont = await pdfDoc.embedFont(fontBytes);

const page = pdfDoc.addPage();

const text = 'This is text in an embedded font!';
const textSize = 35;
const textWidth = customFont.widthOfTextAtSize(text, textSize);
const textHeight = customFont.heightAtSize(textSize);

page.drawText(text, {
  x: 40,
  y: 450,
  size: textSize,
  font: customFont,
  color: rgb(0, 0.53, 0.71),
});
page.drawRectangle({
  x: 40,
  y: 450,
  width: textWidth,
  height: textHeight,
  borderColor: rgb(1, 0, 0),
  borderWidth: 1.5,
});

const pdfBytes = await pdfDoc.save();

await Deno.writeFile('out.pdf', pdfBytes);
```

If you save this script as `custom-font.ts`, you can execute it with the following command:

```
deno run --allow-write --allow-net custom-font.ts
```

The resulting `out.pdf` file will look like [this PDF](../wiki/assets/pdfs/examples/embed_font_and_measure_text.pdf).

## Complete Examples

The [usage examples](../wiki/#usage-examples) provide code that is brief and to the point, demonstrating the different features of `pdf`. You can find complete working examples in the [`apps/`](../wiki/apps/) directory. These apps are used to do manual testing of `pdf` before every release (in addition to the [automated tests](../wiki/tests/)).

There are currently four apps:

- [**`node`**](../wiki/apps/node/) - contains [tests](../wiki/apps/node/tests/) for `pdf` in Node environments. These tests are a handy reference when trying to save/load PDFs, fonts, or images with `pdf` from the filesystem. They also allow you to quickly open your PDFs in different viewers (Acrobat, Preview, Foxit, Chrome, Firefox, etc...) to ensure compatibility.
- [**`web`**](../wiki/apps/web/) - contains [tests](../wiki/apps/web/) for `pdf` in browser environments. These tests are a handy reference when trying to save/load PDFs, fonts, or images with `pdf` in a browser environment.
- [**`rn`**](../wiki/apps/rn) - contains [tests](../wiki/apps/rn/src/tests/) for `pdf` in React Native environments. These tests are a handy reference when trying to save/load PDFs, fonts, or images with `pdf` in a React Native environment.
- [**`deno`**](../wiki/apps/deno) - contains [tests](../wiki/apps/deno/tests/) for `pdf` in Deno environments. These tests are a handy reference when trying to save/load PDFs, fonts, or images with `pdf` from the filesystem.

## Installation

### NPM Module

To install the latest stable version:

```bash
# With npm
npm install --save pdf

# With yarn
yarn add @chr33s/pdf
```

This assumes you're using [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/lang/en/) as your package manager.

## Fontkit Installation

`pdf` relies upon a sister module to support embedding custom fonts: [`@chr33s/fontkit`](https://www.npmjs.com/package/@chr33s/fontkit). You must add the `@chr33s/fontkit` module to your project and register it using `pdfDoc.registerFontkit(...)` before embedding custom fonts (see the [font embedding example](../wiki/#embed-font-and-measure-text)). This module is not included by default because not all users need it, and it increases bundle size.

Installing this module is easy. Just like `pdf` itself, `@chr33s/fontkit` can be installed with `npm`/`yarn`.

### Fontkit NPM Module

```bash
# With npm
npm install --save @chr33s/fontkit

# With yarn
yarn add @chr33s/fontkit
```

To register the `fontkit` instance:

<!-- prettier-ignore -->
```js
import { PDFDocument } from '@chr33s/pdf'
import fontkit from '@chr33s/fontkit'

const pdfDoc = await PDFDocument.create()
pdfDoc.registerFontkit(fontkit)
```

## Documentation

API documentation is available on the project site at https://pdf.js.org/docs/api/.

The repo for the project site (and generated documentation files) is
located here: https://github.com/chr33s/pdf-docs.

## Fonts and Unicode

When working with PDFs, you will frequently come across the terms "character encoding" and "font". If you have experience in web development, you may wonder why these are so prevalent. Aren't they just annoying details that you shouldn't need to worry about? Shouldn't PDF libraries and readers be able to handle all of this for you like web browsers can? Unfortunately, this is not the case. The nature of the PDF file format makes it very difficult to avoid thinking about character encodings and fonts when working with PDFs.

`pdf` does its best to simplify things for you. But it can't perform magic. This means you should be aware of the following:

- **There are 14 standard fonts** defined in the PDF specification. They are as follows: _Times Roman_ (normal, bold, and italic), _Helvetica_ (normal, bold, and italic), _Courier_ (normal, bold, and italic), _ZapfDingbats_ (normal), and _Symbol_ (normal). These 14 fonts are guaranteed to be available in PDF readers. As such, you do not need to embed any font data if you wish to use one of these fonts. You can use a standard font like so:
  <!-- prettier-ignore -->
  ```js
  import { PDFDocument, StandardFonts } from '@chr33s/pdf'
  const pdfDoc = await PDFDocument.create()
  const courierFont = await pdfDoc.embedFont(StandardFonts.Courier)
  const page = pdfDoc.addPage()
  page.drawText('Some boring latin text in the Courier font', {
    font: courierFont,
  })
  ```
- **The standard fonts do not support all characters** available in Unicode. The Times Roman, Helvetica, and Courier fonts use WinAnsi encoding (aka [Windows-1252](https://en.wikipedia.org/wiki/Windows-1252)). The WinAnsi character set only supports 218 characters in the Latin alphabet. For this reason, many users will find the standard fonts insufficient for their use case. This is unfortunate, but there's nothing that PDF libraries can do to change this. This is a result of the PDF specification and its age. Note that the [ZapfDingbats](https://en.wikipedia.org/wiki/Zapf_Dingbats) and [Symbol](../wiki/%3Chttps://en.wikipedia.org/wiki/Symbol_(typeface)>) fonts use their own specialized encodings that support 203 and 194 characters, respectively. However, the characters they support are not useful for most use cases. See [here](../wiki/assets/pdfs/standard_fonts_demo.pdf) for an example of all 14 standard fonts.
- **You can use characters outside the Latin alphabet** by embedding your own fonts. Embedding your own font requires to you load the font data (from a file or via a network request, for example) and pass it to the `embedFont` method. When you embed your own font, you can use any Unicode characters that it supports. This capability frees you from the limitations imposed by the standard fonts. Most PDF files use embedded fonts. You can embed and use a custom font like so ([see also](../wiki/#embed-font-and-measure-text)):
  <!-- prettier-ignore -->
  ```js
  import { PDFDocument } from '@chr33s/pdf'
  import fontkit from '@chr33s/fontkit'

  const url = 'https://pdf.js.org/assets/ubuntu/Ubuntu-R.ttf'
  const fontBytes = await fetch(url).then((res) => res.arrayBuffer())

  const pdfDoc = await PDFDocument.create()

  pdfDoc.registerFontkit(fontkit)
  const ubuntuFont = await pdfDoc.embedFont(fontBytes)

  const page = pdfDoc.addPage()
  page.drawText('Some fancy Unicode text in the ŪЬȕǹƚü font', {
    font: ubuntuFont,
  })
  ```

Note that encoding errors will be thrown if you try to use a character with a font that does not support it. For example, `Ω` is not in the WinAnsi character set. So trying to draw it on a page with the standard Helvetica font will throw the following error:

```
Error: WinAnsi cannot encode "Ω" (0x03a9)
    at Encoding.encodeUnicodeCodePoint
```

### Font Subsetting

Embedding a font in a PDF document will typically increase the file's size. You can reduce the amount a file's size is increased by subsetting the font so that only the necessary characters are embedded. You can subset a font by setting the [`subset` option](https://pdf.js.org/docs/api/interfaces/embedfontoptions#optional-subset) to `true`. For example:

```js
const font = await pdfDoc.embedFont(fontBytes, { subset: true });
```

Note that subsetting does not work for all fonts. See https://github.com/chr33s/pdf/issues/207#issuecomment-537210471 for additional details.

## Creating and Filling Forms

`pdf` can create, fill, and read PDF form fields. The following field types are supported:

- [Buttons](https://pdf.js.org/docs/api/classes/pdfbutton)
- [Check Boxes](https://pdf.js.org/docs/api/classes/pdfcheckbox)
- [Dropdowns](https://pdf.js.org/docs/api/classes/pdfdropdown)
- [Option Lists](https://pdf.js.org/docs/api/classes/pdfoptionlist)
- [Radio Groups](https://pdf.js.org/docs/api/classes/pdfradiogroup)
- [Text Fields](https://pdf.js.org/docs/api/classes/pdftextfield)

See the [form creation](../wiki/#create-form) and [form filling](../wiki/#fill-form) usage examples for code samples. Tests 1, 14, 15, 16, and 17 in the [complete examples](../wiki/#complete-examples) contain working example code for form creation and filling in a variety of different JS environments.

**IMPORTANT:** The default font used to display text in buttons, dropdowns, option lists, and text fields is the standard Helvetica font. This font only supports characters in the latin alphabet (see [Fonts and Unicode](../wiki/#fonts-and-unicode) for details). This means that if any of these field types are created or modified to contain text outside the latin alphabet (as is often the case), you will need to embed and use a custom font to update the field appearances. Otherwise an error will be thrown (likely when you save the `PDFDocument`).

You can use an embedded font when filling form fields as follows:

```js
import { PDFDocument } from '@chr33s/pdf';
import fontkit from '@chr33s/fontkit';

// Fetch the PDF with form fields
const formUrl = 'https://pdf.js.org/assets/dod_character.pdf';
const formBytes = await fetch(formUrl).then((res) => res.arrayBuffer());

// Fetch the Ubuntu font
const fontUrl = 'https://pdf.js.org/assets/ubuntu/Ubuntu-R.ttf';
const fontBytes = await fetch(fontUrl).then((res) => res.arrayBuffer());

// Load the PDF with form fields
const pdfDoc = await PDFDocument.load(formBytes);

// Embed the Ubuntu font
pdfDoc.registerFontkit(fontkit);
const ubuntuFont = await pdfDoc.embedFont(fontBytes);

// Get two text fields from the form
const form = pdfDoc.getForm();
const nameField = form.getTextField('CharacterName 2');
const ageField = form.getTextField('Age');

// Fill the text fields with some fancy Unicode characters (outside
// the WinAnsi latin character set)
nameField.setText('Ӎӑȑїõ');
ageField.setText('24 ŷȇȁŗš');

// **Key Step:** Update the field appearances with the Ubuntu font
form.updateFieldAppearances(ubuntuFont);

// Save the PDF with filled form fields
const pdfBytes = await pdfDoc.save();
```

### Handy Methods for Filling, Creating, and Reading Form Fields

Existing form fields can be accessed with the following methods of [`PDFForm`](https://pdf.js.org/docs/api/classes/pdfform):

- [`PDFForm.getButton`](https://pdf.js.org/docs/api/classes/pdfform#getbutton)
- [`PDFForm.getCheckBox`](https://pdf.js.org/docs/api/classes/pdfform#getcheckbox)
- [`PDFForm.getDropdown`](https://pdf.js.org/docs/api/classes/pdfform#getdropdown)
- [`PDFForm.getOptionList`](https://pdf.js.org/docs/api/classes/pdfform#getoptionlist)
- [`PDFForm.getRadioGroup`](https://pdf.js.org/docs/api/classes/pdfform#getradiogroup)
- [`PDFForm.getTextField`](https://pdf.js.org/docs/api/classes/pdfform#gettextfield)

New form fields can be created with the following methods of [`PDFForm`](https://pdf.js.org/docs/api/classes/pdfform):

- [`PDFForm.createButton`](https://pdf.js.org/docs/api/classes/pdfform#createbutton)
- [`PDFForm.createCheckBox`](https://pdf.js.org/docs/api/classes/pdfform#createcheckbox)
- [`PDFForm.createDropdown`](https://pdf.js.org/docs/api/classes/pdfform#createdropdown)
- [`PDFForm.createOptionList`](https://pdf.js.org/docs/api/classes/pdfform#createoptionlist)
- [`PDFForm.createRadioGroup`](https://pdf.js.org/docs/api/classes/pdfform#createradiogroup)
- [`PDFForm.createTextField`](https://pdf.js.org/docs/api/classes/pdfform#createtextfield)

Below are some of the most commonly used methods for reading and filling the aforementioned subclasses of [`PDFField`](https://pdf.js.org/docs/api/classes/pdffield):

- [`PDFCheckBox.check`](https://pdf.js.org/docs/api/classes/pdfcheckbox#check)
- [`PDFCheckBox.uncheck`](https://pdf.js.org/docs/api/classes/pdfcheckbox#uncheck)
- [`PDFCheckBox.isChecked`](https://pdf.js.org/docs/api/classes/pdfcheckbox#ischecked)

---

- [`PDFDropdown.select`](https://pdf.js.org/docs/api/classes/pdfdropdown#select)
- [`PDFDropdown.clear`](https://pdf.js.org/docs/api/classes/pdfdropdown#clear)
- [`PDFDropdown.getSelected`](https://pdf.js.org/docs/api/classes/pdfdropdown#getselected)
- [`PDFDropdown.getOptions`](https://pdf.js.org/docs/api/classes/pdfdropdown#getoptions)
- [`PDFDropdown.addOptions`](https://pdf.js.org/docs/api/classes/pdfdropdown#addoptions)

---

- [`PDFOptionList.select`](https://pdf.js.org/docs/api/classes/pdfoptionlist#select)
- [`PDFOptionList.clear`](https://pdf.js.org/docs/api/classes/pdfoptionlist#clear)
- [`PDFOptionList.getSelected`](https://pdf.js.org/docs/api/classes/pdfoptionlist#getselected)
- [`PDFOptionList.getOptions`](https://pdf.js.org/docs/api/classes/pdfoptionlist#getoptions)
- [`PDFOptionList.addOptions`](https://pdf.js.org/docs/api/classes/pdfoptionlist#addoptions)

---

- [`PDFRadioGroup.select`](https://pdf.js.org/docs/api/classes/pdfradiogroup#select)
- [`PDFRadioGroup.clear`](https://pdf.js.org/docs/api/classes/pdfradiogroup#clear)
- [`PDFRadioGroup.getSelected`](https://pdf.js.org/docs/api/classes/pdfradiogroup#getselected)
- [`PDFRadioGroup.getOptions`](https://pdf.js.org/docs/api/classes/pdfradiogroup#getoptions)
- [`PDFRadioGroup.addOptionToPage`](https://pdf.js.org/docs/api/classes/pdfradiogroup#addoptiontopage)

---

- [`PDFTextField.setText`](https://pdf.js.org/docs/api/classes/pdftextfield#settext)
- [`PDFTextField.getText`](https://pdf.js.org/docs/api/classes/pdftextfield#gettext)
- [`PDFTextField.setMaxLength`](https://pdf.js.org/docs/api/classes/pdftextfield#setmaxlength)
- [`PDFTextField.getMaxLength`](https://pdf.js.org/docs/api/classes/pdftextfield#getmaxlength)
- [`PDFTextField.removeMaxLength`](https://pdf.js.org/docs/api/classes/pdftextfield#removemaxlength)

## Limitations

- `pdf` **can** extract the content of text fields (see [`PDFTextField.getText`](https://pdf.js.org/docs/api/classes/pdftextfield#gettext)), but it **cannot** extract plain text on a page outside of a form field. This is a difficult feature to implement, but it is within the scope of this library and may be added to `pdf` in the future. See
  [#93](https://github.com/chr33s/pdf/issues/93),
  [#137](https://github.com/chr33s/pdf/issues/137),
  [#177](https://github.com/chr33s/pdf/issues/177),
  [#329](https://github.com/chr33s/pdf/issues/329), and
  [#380](https://github.com/chr33s/pdf/issues/380).
- `pdf` **can** remove and edit the content of text fields (see [`PDFTextField.setText`](https://pdf.js.org/docs/api/classes/pdftextfield#settext)), but it does **not** provide APIs for removing or editing text on a page outside of a form field. This is also a difficult feature to implement, but is within the scope of `pdf` and may be added in the future. See
  [#93](https://github.com/chr33s/pdf/issues/93),
  [#137](https://github.com/chr33s/pdf/issues/137),
  [#177](https://github.com/chr33s/pdf/issues/177),
  [#329](https://github.com/chr33s/pdf/issues/329), and
  [#380](https://github.com/chr33s/pdf/issues/380).
- `pdf` does **not** support the use of HTML or CSS when adding content to a PDF. Similarly, `pdf` **cannot** embed HTML/CSS content into PDFs. As convenient as such a feature might be, it would be extremely difficult to implement and is far beyond the scope of this library. If this capability is something you need, consider using [Puppeteer](https://github.com/puppeteer/puppeteer).

## Help and Discussion

[Discussions](https://github.com/chr33s/pdf/discussions) is the best place to chat with us, ask questions, and learn more about pdf!

See also [MAINTAINERSHIP.md#communication](../wiki/docs/MAINTAINERSHIP#communication) and [MAINTAINERSHIP.md#discord](../wiki/docs/MAINTAINERSHIP#discord).

## Encryption Handling

**`@chr33s/pdf` does support encrypted documents.**

To load a document, use this:

```js
// Load a random document you know nothing about:
const doc = PDFDocument.load(content, { ignoreEncryption: true });
// Check if the document is encrypted:
const isEncrypted = doc.isEncrypted;
// If isEncrypted is true, you know the you need to ask the user for the password.
```

If you know the password of the document, or if it was provided by the user, you can now open the document with it:

```js
// Load an encrypted document with its password:
const password = 'The password';
const doc = PDFDocument.load(content, { ignoreEncryption: true, password });
```

## Contributing

We welcome contributions from the open source community! If you are interested in contributing to `pdf`, please take a look at the [CONTRIBUTING.md](../wiki/docs/CONTRIBUTING) file. It contains information to help you get `pdf` setup and running on your machine. (We try to make this as simple and fast as possible! :rocket:)

## Maintainership

Check out [MAINTAINERSHIP.md](../wiki/docs/MAINTAINERSHIP) for details on how this repo is maintained and how we use [issues](../wiki/docs/MAINTAINERSHIP#issues), [PRs](../wiki/docs/MAINTAINERSHIP#pull-requests), and [discussions](../wiki/docs/MAINTAINERSHIP#discussions).

## Tutorials and Cool Stuff

- [labelmake](https://github.com/hand-dot/labelmake) - a library for declarative PDF generation created by @hand-dot
- [Möbius Printing helper](https://shreevatsa.net/mobius-print/) - a tool created by @shreevatsa
- [Extract PDF pages](https://shreevatsa.net/pdf-pages/) - a tool created by @shreevatsa
- [Travel certificate generator](https://github.com/LAB-MI/deplacement-covid-19) - a tool that creates travel certificates for French citizens under quarantine due to COVID-19
- [How to use pdf in AWS Lambdas](https://medium.com/swlh/create-pdf-using-pdf-on-serverless-aws-lambda-e9506246dc88) - a tutorial written by Crespo Wang
- [Working With PDFs in Node.js Using pdf](http://thecodebarbarian.com/working-with-pdfs-in-node-js.html) - a tutorial by Valeri Karpov
- [Electron app for resizing PDFs](https://github.com/vegarringdal/simple-pdf-resizer) - a tool created by @vegarringdal
- [PDF Shelter](https://pdfshelter.com) - online PDF manipulation tools by Lucas Morais

## Prior Art

- [`pdfkit`](https://github.com/devongovett/pdfkit) is a PDF generation library for Node and the Browser. This library was immensely helpful as a reference and existence proof when creating `pdf`. `pdfkit`'s code for [font embedding](../wiki/src/core/embedders/CustomFontEmbedder.ts#L17-L21), [PNG embedding](../wiki/src/core/embedders/PngEmbedder.ts#L7-L11), and [JPG embedding](../wiki/src/core/embedders/JpegEmbedder.ts#L25-L29) was especially useful.
- [`pdf.js`](https://github.com/mozilla/pdf.js) is a PDF rendering library for the Browser. This library was helpful as a reference when writing `pdf`'s parser. Some of the code for stream decoding was [ported directly to TypeScript](../wiki/_media/streams) for use in `pdf`.
- [`pdfbox`](https://pdfbox.apache.org/) is a PDF generation and modification library written in Java. This library was an invaluable reference when implementing form creation and filling APIs for `pdf`.
- [`jspdf`](https://github.com/MrRio/jsPDF) is a PDF generation library for the browser.
- [`pdfmake`](https://github.com/bpampuch/pdfmake) is a PDF generation library for the browser.
- [`hummus`](https://github.com/galkahana/HummusJS) is a PDF generation and modification library for Node environments. `hummus` is a Node wrapper around a [C++ library](https://github.com/galkahana/PDF-Writer), so it doesn't work in many JavaScript environments - like the Browser or React Native.
- [`react-native-pdf`](https://github.com/Hopding/react-native-pdf) is a PDF generation and modification library for React Native environments. `react-native-pdf` is a wrapper around [C++](https://github.com/galkahana/PDF-Writer) and [Java](https://github.com/TomRoush/PdfBox-Android) libraries.
- [`pdfassembler`](https://github.com/DevelopingMagic/pdfassembler) is a PDF generation and modification library for Node and the browser. It requires some knowledge about the logical structure of PDF documents to use.

## Git History Rewrite

This repo used to contain a file called `pdf_specification.pdf` in the root directory. This was a copy of the [PDF 1.7 specification](https://www.adobe.com/content/dam/acom/en/devnet/pdf/pdfs/PDF32000_2008.pdf), which is made freely available by Adobe. On 8/30/2021, we received a DMCA complaint requiring us to remove the file from this repo. Simply removing the file via a new commit to `master` was insufficient to satisfy the complaint. The file needed to be completely removed from the repo's git history. Unfortunately, the file was added over two years ago, this meant we had to rewrite the repo's git history and force push to `master` 😔.

### Steps We Took

We removed the file and rewrote the repo's history using [BFG Repo-Cleaner](https://rtyley.github.io/bfg-repo-cleaner/) as outlined [here](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository). For full transparency, here are the exact commands we ran:

```
$ git clone git@github.com:Hopding/pdf.git
$ cd pdf
$ rm pdf_specification.pdf
$ git commit -am 'Remove pdf_specification.pdf'
$ bfg --delete-files pdf_specification.pdf
$ git reflog expire --expire=now --all && git gc --prune=now --aggressive
$ git push --force
```

### Why Should I Care?

If you're a user of `pdf`, you shouldn't care! Just keep on using `pdf` like normal 😃 ✨!

If you are a `pdf` developer (meaning you've forked `pdf` and/or have an open PR) then this does impact you. If you forked or cloned the repo prior to 8/30/2021 then your fork's git history is out of sync with this repo's `master` branch. Unfortunately, this will likely be a headache for you to deal with. Sorry! We didn't want to rewrite the history, but there really was no alternative.

It's important to note that pdf's _source code_ has not changed at all. It's exactly the same as it was before the git history rewrite. The repo still has the exact same number of commits (and even the same commit contents, except for the commit that added `pdf_specification.pdf`). What has changed are the SHAs of those commits.

The simplest way to deal with this fact is to:

1. Reclone pdf
2. Manually copy any changes you've made from your old clone to the new one
3. Use your new clone going forward
4. Reopen your unmerged PRs using your new clone

See this [StackOverflow answer](https://stackoverflow.com/a/48268766) for a great, in depth explanation of what a git history rewrite entails.

## License

[MIT](../wiki/_media/LICENSE)

## Classes

- [AppearanceCharacteristics](../wiki/Pdf.Class.AppearanceCharacteristics)
- [Cache](../wiki/Pdf.Class.Cache)
- [CombedTextLayoutError](../wiki/Pdf.Class.CombedTextLayoutError)
- [CorruptPageTreeError](../wiki/Pdf.Class.CorruptPageTreeError)
- [CustomFontEmbedder](../wiki/Pdf.Class.CustomFontEmbedder)
- [CustomFontSubsetEmbedder](../wiki/Pdf.Class.CustomFontSubsetEmbedder)
- [EncryptedPDFError](../wiki/Pdf.Class.EncryptedPDFError)
- [ExceededMaxLengthError](../wiki/Pdf.Class.ExceededMaxLengthError)
- [FieldAlreadyExistsError](../wiki/Pdf.Class.FieldAlreadyExistsError)
- [FieldExistsAsNonTerminalError](../wiki/Pdf.Class.FieldExistsAsNonTerminalError)
- [FileEmbedder](../wiki/Pdf.Class.FileEmbedder)
- [FontkitNotRegisteredError](../wiki/Pdf.Class.FontkitNotRegisteredError)
- [ForeignPageError](../wiki/Pdf.Class.ForeignPageError)
- [IndexOutOfBoundsError](../wiki/Pdf.Class.IndexOutOfBoundsError)
- [InvalidAcroFieldValueError](../wiki/Pdf.Class.InvalidAcroFieldValueError)
- [InvalidFieldNamePartError](../wiki/Pdf.Class.InvalidFieldNamePartError)
- [InvalidMaxLengthError](../wiki/Pdf.Class.InvalidMaxLengthError)
- [InvalidPDFDateStringError](../wiki/Pdf.Class.InvalidPDFDateStringError)
- [InvalidTargetIndexError](../wiki/Pdf.Class.InvalidTargetIndexError)
- [JpegEmbedder](../wiki/Pdf.Class.JpegEmbedder)
- [MethodNotImplementedError](../wiki/Pdf.Class.MethodNotImplementedError)
- [MissingCatalogError](../wiki/Pdf.Class.MissingCatalogError)
- [MissingDAEntryError](../wiki/Pdf.Class.MissingDAEntryError)
- [MissingKeywordError](../wiki/Pdf.Class.MissingKeywordError)
- [MissingOnValueCheckError](../wiki/Pdf.Class.MissingOnValueCheckError)
- [MissingPageContentsEmbeddingError](../wiki/Pdf.Class.MissingPageContentsEmbeddingError)
- [MissingPDFHeaderError](../wiki/Pdf.Class.MissingPDFHeaderError)
- [MissingTfOperatorError](../wiki/Pdf.Class.MissingTfOperatorError)
- [MultiSelectValueError](../wiki/Pdf.Class.MultiSelectValueError)
- [NextByteAssertionError](../wiki/Pdf.Class.NextByteAssertionError)
- [NoSuchFieldError](../wiki/Pdf.Class.NoSuchFieldError)
- [NumberParsingError](../wiki/Pdf.Class.NumberParsingError)
- [PageEmbeddingMismatchedContextError](../wiki/Pdf.Class.PageEmbeddingMismatchedContextError)
- [PDFAcroButton](../wiki/Pdf.Class.PDFAcroButton)
- [PDFAcroCheckBox](../wiki/Pdf.Class.PDFAcroCheckBox)
- [PDFAcroChoice](../wiki/Pdf.Class.PDFAcroChoice)
- [PDFAcroComboBox](../wiki/Pdf.Class.PDFAcroComboBox)
- [PDFAcroField](../wiki/Pdf.Class.PDFAcroField)
- [PDFAcroForm](../wiki/Pdf.Class.PDFAcroForm)
- [PDFAcroListBox](../wiki/Pdf.Class.PDFAcroListBox)
- [PDFAcroNonTerminal](../wiki/Pdf.Class.PDFAcroNonTerminal)
- [PDFAcroPushButton](../wiki/Pdf.Class.PDFAcroPushButton)
- [PDFAcroRadioButton](../wiki/Pdf.Class.PDFAcroRadioButton)
- [PDFAcroSignature](../wiki/Pdf.Class.PDFAcroSignature)
- [PDFAcroTerminal](../wiki/Pdf.Class.PDFAcroTerminal)
- [PDFAcroText](../wiki/Pdf.Class.PDFAcroText)
- [PDFAnnotation](../wiki/Pdf.Class.PDFAnnotation)
- [PDFArray](../wiki/Pdf.Class.PDFArray)
- [PDFArrayIsNotRectangleError](../wiki/Pdf.Class.PDFArrayIsNotRectangleError)
- [PDFBool](../wiki/Pdf.Class.PDFBool)
- [PDFButton](../wiki/Pdf.Class.PDFButton)
- [PDFCatalog](../wiki/Pdf.Class.PDFCatalog)
- [PDFCheckBox](../wiki/Pdf.Class.PDFCheckBox)
- [PDFContentStream](../wiki/Pdf.Class.PDFContentStream)
- [PDFContext](../wiki/Pdf.Class.PDFContext)
- [PDFCrossRefSection](../wiki/Pdf.Class.PDFCrossRefSection)
- [PDFCrossRefStream](../wiki/Pdf.Class.PDFCrossRefStream)
- [PDFDict](../wiki/Pdf.Class.PDFDict)
- [PDFDocument](../wiki/Pdf.Class.PDFDocument)
- [PDFDropdown](../wiki/Pdf.Class.PDFDropdown)
- [PDFEmbeddedPage](../wiki/Pdf.Class.PDFEmbeddedPage)
- [PDFField](../wiki/Pdf.Class.PDFField)
- [PDFFlateStream](../wiki/Pdf.Class.PDFFlateStream)
- [PDFFont](../wiki/Pdf.Class.PDFFont)
- [PDFForm](../wiki/Pdf.Class.PDFForm)
- [PDFHeader](../wiki/Pdf.Class.PDFHeader)
- [PDFHexString](../wiki/Pdf.Class.PDFHexString)
- [PDFImage](../wiki/Pdf.Class.PDFImage)
- [PDFInvalidObject](../wiki/Pdf.Class.PDFInvalidObject)
- [PDFInvalidObjectParsingError](../wiki/Pdf.Class.PDFInvalidObjectParsingError)
- [PDFJavaScript](../wiki/Pdf.Class.PDFJavaScript)
- [PDFName](../wiki/Pdf.Class.PDFName)
- [PDFNumber](../wiki/Pdf.Class.PDFNumber)
- [PDFObject](../wiki/Pdf.Class.PDFObject)
- [PDFObjectCopier](../wiki/Pdf.Class.PDFObjectCopier)
- [PDFObjectParser](../wiki/Pdf.Class.PDFObjectParser)
- [PDFObjectParsingError](../wiki/Pdf.Class.PDFObjectParsingError)
- [PDFObjectStream](../wiki/Pdf.Class.PDFObjectStream)
- [PDFObjectStreamParser](../wiki/Pdf.Class.PDFObjectStreamParser)
- [PDFOperator](../wiki/Pdf.Class.PDFOperator)
- [PDFOptionList](../wiki/Pdf.Class.PDFOptionList)
- [PDFPage](../wiki/Pdf.Class.PDFPage)
- [PDFPageEmbedder](../wiki/Pdf.Class.PDFPageEmbedder)
- [PDFPageLeaf](../wiki/Pdf.Class.PDFPageLeaf)
- [PDFPageTree](../wiki/Pdf.Class.PDFPageTree)
- [PDFParser](../wiki/Pdf.Class.PDFParser)
- [PDFParsingError](../wiki/Pdf.Class.PDFParsingError)
- [PDFRadioGroup](../wiki/Pdf.Class.PDFRadioGroup)
- [PDFRawStream](../wiki/Pdf.Class.PDFRawStream)
- [PDFRef](../wiki/Pdf.Class.PDFRef)
- [PDFSecurity](../wiki/Pdf.Class.PDFSecurity)
- [PDFSignature](../wiki/Pdf.Class.PDFSignature)
- [PDFStream](../wiki/Pdf.Class.PDFStream)
- [PDFStreamParsingError](../wiki/Pdf.Class.PDFStreamParsingError)
- [PDFStreamWriter](../wiki/Pdf.Class.PDFStreamWriter)
- [PDFString](../wiki/Pdf.Class.PDFString)
- [PDFSvg](../wiki/Pdf.Class.PDFSvg)
- [PDFTextField](../wiki/Pdf.Class.PDFTextField)
- [PDFTrailer](../wiki/Pdf.Class.PDFTrailer)
- [PDFTrailerDict](../wiki/Pdf.Class.PDFTrailerDict)
- [PDFWidgetAnnotation](../wiki/Pdf.Class.PDFWidgetAnnotation)
- [PDFWriter](../wiki/Pdf.Class.PDFWriter)
- [PDFXRefStreamParser](../wiki/Pdf.Class.PDFXRefStreamParser)
- [PngEmbedder](../wiki/Pdf.Class.PngEmbedder)
- [PrivateConstructorError](../wiki/Pdf.Class.PrivateConstructorError)
- [RemovePageFromEmptyDocumentError](../wiki/Pdf.Class.RemovePageFromEmptyDocumentError)
- [ReparseError](../wiki/Pdf.Class.ReparseError)
- [RichTextFieldReadError](../wiki/Pdf.Class.RichTextFieldReadError)
- [StalledParserError](../wiki/Pdf.Class.StalledParserError)
- [StandardFontEmbedder](../wiki/Pdf.Class.StandardFontEmbedder)
- [UnbalancedParenthesisError](../wiki/Pdf.Class.UnbalancedParenthesisError)
- [UnexpectedFieldTypeError](../wiki/Pdf.Class.UnexpectedFieldTypeError)
- [UnexpectedObjectTypeError](../wiki/Pdf.Class.UnexpectedObjectTypeError)
- [UnrecognizedStreamTypeError](../wiki/Pdf.Class.UnrecognizedStreamTypeError)
- [UnsupportedEncodingError](../wiki/Pdf.Class.UnsupportedEncodingError)
- [ViewerPreferences](../wiki/Pdf.Class.ViewerPreferences)

## Interfaces

- [AttachmentOptions](../wiki/Pdf.Interface.AttachmentOptions)
- [Base64SaveOptions](../wiki/Pdf.Interface.Base64SaveOptions)
- [CMYK](../wiki/Pdf.Interface.CMYK)
- [CombedTextLayout](../wiki/Pdf.Interface.CombedTextLayout)
- [CreateOptions](../wiki/Pdf.Interface.CreateOptions)
- [Degrees](../wiki/Pdf.Interface.Degrees)
- [DrawLinesOfTextOptions](../wiki/Pdf.Interface.DrawLinesOfTextOptions)
- [DrawTextLinesOptions](../wiki/Pdf.Interface.DrawTextLinesOptions)
- [DrawTextOptions](../wiki/Pdf.Interface.DrawTextOptions)
- [Embeddable](../wiki/Pdf.Interface.Embeddable)
- [EmbedFontOptions](../wiki/Pdf.Interface.EmbedFontOptions)
- [Grayscale](../wiki/Pdf.Interface.Grayscale)
- [LayoutBounds](../wiki/Pdf.Interface.LayoutBounds)
- [LayoutCombedTextOptions](../wiki/Pdf.Interface.LayoutCombedTextOptions)
- [LayoutSinglelineTextOptions](../wiki/Pdf.Interface.LayoutSinglelineTextOptions)
- [LayoutTextOptions](../wiki/Pdf.Interface.LayoutTextOptions)
- [LoadOptions](../wiki/Pdf.Interface.LoadOptions)
- [MultilineTextLayout](../wiki/Pdf.Interface.MultilineTextLayout)
- [PageBoundingBox](../wiki/Pdf.Interface.PageBoundingBox)
- [PDFPageDrawCircleOptions](../wiki/Pdf.Interface.PDFPageDrawCircleOptions)
- [PDFPageDrawEllipseOptions](../wiki/Pdf.Interface.PDFPageDrawEllipseOptions)
- [PDFPageDrawImageOptions](../wiki/Pdf.Interface.PDFPageDrawImageOptions)
- [PDFPageDrawLineOptions](../wiki/Pdf.Interface.PDFPageDrawLineOptions)
- [PDFPageDrawPageOptions](../wiki/Pdf.Interface.PDFPageDrawPageOptions)
- [PDFPageDrawRectangleOptions](../wiki/Pdf.Interface.PDFPageDrawRectangleOptions)
- [PDFPageDrawSquareOptions](../wiki/Pdf.Interface.PDFPageDrawSquareOptions)
- [PDFPageDrawSVGElementOptions](../wiki/Pdf.Interface.PDFPageDrawSVGElementOptions)
- [PDFPageDrawSVGOptions](../wiki/Pdf.Interface.PDFPageDrawSVGOptions)
- [PDFPageDrawTextOptions](../wiki/Pdf.Interface.PDFPageDrawTextOptions)
- [Position](../wiki/Pdf.Interface.Position)
- [Radians](../wiki/Pdf.Interface.Radians)
- [RGB](../wiki/Pdf.Interface.RGB)
- [SaveOptions](../wiki/Pdf.Interface.SaveOptions)
- [SecurityOptions](../wiki/Pdf.Interface.SecurityOptions)
- [SetTitleOptions](../wiki/Pdf.Interface.SetTitleOptions)
- [SinglelineTextLayout](../wiki/Pdf.Interface.SinglelineTextLayout)
- [TextPosition](../wiki/Pdf.Interface.TextPosition)

## Type Aliases

- [AcroButtonFlag](../wiki/Pdf.TypeAlias.AcroButtonFlag)
- [AcroChoiceFlag](../wiki/Pdf.TypeAlias.AcroChoiceFlag)
- [AcroFieldFlag](../wiki/Pdf.TypeAlias.AcroFieldFlag)
- [AcroTextFlag](../wiki/Pdf.TypeAlias.AcroTextFlag)
- [AFRelationship](../wiki/Pdf.TypeAlias.AFRelationship)
- [AnnotationFlag](../wiki/Pdf.TypeAlias.AnnotationFlag)
- [AppearanceMapping](../wiki/Pdf.TypeAlias.AppearanceMapping)
- [AppearanceProviderFor](../wiki/Pdf.TypeAlias.AppearanceProviderFor)
- [BlendMode](../wiki/Pdf.TypeAlias.BlendMode)
- [Color](../wiki/Pdf.TypeAlias.Color)
- [Coordinates](../wiki/Pdf.TypeAlias.Coordinates)
- [Duplex](../wiki/Pdf.TypeAlias.Duplex)
- [FillRule](../wiki/Pdf.TypeAlias.FillRule)
- [GraphicElement](../wiki/Pdf.TypeAlias.GraphicElement)
- [ImageAlignment](../wiki/Pdf.TypeAlias.ImageAlignment)
- [LineCapStyle](../wiki/Pdf.TypeAlias.LineCapStyle)
- [LineJoinStyle](../wiki/Pdf.TypeAlias.LineJoinStyle)
- [LinkElement](../wiki/Pdf.TypeAlias.LinkElement)
- [NonFullScreenPageMode](../wiki/Pdf.TypeAlias.NonFullScreenPageMode)
- [ParseSpeed](../wiki/Pdf.TypeAlias.ParseSpeed)
- [PrintScaling](../wiki/Pdf.TypeAlias.PrintScaling)
- [ReadingDirection](../wiki/Pdf.TypeAlias.ReadingDirection)
- [Rotation](../wiki/Pdf.TypeAlias.Rotation)
- [Size](../wiki/Pdf.TypeAlias.Size)
- [Space](../wiki/Pdf.TypeAlias.Space)
- [StandardFont](../wiki/Pdf.TypeAlias.StandardFont)
- [TextAlignment](../wiki/Pdf.TypeAlias.TextAlignment)
- [TextRenderingMode](../wiki/Pdf.TypeAlias.TextRenderingMode)
- [TransformationMatrix](../wiki/Pdf.TypeAlias.TransformationMatrix)
- [TypeDescriptor](../wiki/Pdf.TypeAlias.TypeDescriptor)

## Variables

- [AcroButtonFlags](../wiki/Pdf.Variable.AcroButtonFlags)
- [AcroChoiceFlags](../wiki/Pdf.Variable.AcroChoiceFlags)
- [AcroFieldFlags](../wiki/Pdf.Variable.AcroFieldFlags)
- [AcroTextFlags](../wiki/Pdf.Variable.AcroTextFlags)
- [AFRelationship](../wiki/Pdf.Variable.AFRelationship)
- [AnnotationFlags](../wiki/Pdf.Variable.AnnotationFlags)
- [BlendMode](../wiki/Pdf.Variable.BlendMode)
- [CharCodes](../wiki/Pdf.Variable.CharCodes)
- [ColorTypes](../wiki/Pdf.Variable.ColorTypes)
- [defaultButtonAppearanceProvider](../wiki/Pdf.Variable.defaultButtonAppearanceProvider)
- [defaultCheckBoxAppearanceProvider](../wiki/Pdf.Variable.defaultCheckBoxAppearanceProvider)
- [defaultDropdownAppearanceProvider](../wiki/Pdf.Variable.defaultDropdownAppearanceProvider)
- [defaultOptionListAppearanceProvider](../wiki/Pdf.Variable.defaultOptionListAppearanceProvider)
- [defaultRadioGroupAppearanceProvider](../wiki/Pdf.Variable.defaultRadioGroupAppearanceProvider)
- [defaultTextFieldAppearanceProvider](../wiki/Pdf.Variable.defaultTextFieldAppearanceProvider)
- [Duplex](../wiki/Pdf.Variable.Duplex)
- [escapedNewlineChars](../wiki/Pdf.Variable.escapedNewlineChars)
- [FillRule](../wiki/Pdf.Variable.FillRule)
- [ImageAlignment](../wiki/Pdf.Variable.ImageAlignment)
- [LineCapStyle](../wiki/Pdf.Variable.LineCapStyle)
- [LineJoinStyle](../wiki/Pdf.Variable.LineJoinStyle)
- [newlineChars](../wiki/Pdf.Variable.newlineChars)
- [NonFullScreenPageMode](../wiki/Pdf.Variable.NonFullScreenPageMode)
- [PageSizes](../wiki/Pdf.Variable.PageSizes)
- [ParseSpeeds](../wiki/Pdf.Variable.ParseSpeeds)
- [PDFNull](../wiki/Pdf.Variable.PDFNull)
- [PDFOperatorNames](../wiki/Pdf.Variable.PDFOperatorNames)
- [PrintScaling](../wiki/Pdf.Variable.PrintScaling)
- [ReadingDirection](../wiki/Pdf.Variable.ReadingDirection)
- [RotationTypes](../wiki/Pdf.Variable.RotationTypes)
- [StandardFonts](../wiki/Pdf.Variable.StandardFonts)
- [StandardFontValues](../wiki/Pdf.Variable.StandardFontValues)
- [TextAlignment](../wiki/Pdf.Variable.TextAlignment)
- [TextRenderingMode](../wiki/Pdf.Variable.TextRenderingMode)

## Functions

- [addRandomSuffix](../wiki/Pdf.Function.addRandomSuffix)
- [adjustDimsForRotation](../wiki/Pdf.Function.adjustDimsForRotation)
- [appendBezierCurve](../wiki/Pdf.Function.appendBezierCurve)
- [appendQuadraticCurve](../wiki/Pdf.Function.appendQuadraticCurve)
- [arrayAsString](../wiki/Pdf.Function.arrayAsString)
- [asNumber](../wiki/Pdf.Function.asNumber)
- [asPDFName](../wiki/Pdf.Function.asPDFName)
- [asPDFNumber](../wiki/Pdf.Function.asPDFNumber)
- [assertEachIs](../wiki/Pdf.Function.assertEachIs)
- [assertInteger](../wiki/Pdf.Function.assertInteger)
- [assertIs](../wiki/Pdf.Function.assertIs)
- [assertIsOneOf](../wiki/Pdf.Function.assertIsOneOf)
- [assertIsOneOfOrUndefined](../wiki/Pdf.Function.assertIsOneOfOrUndefined)
- [assertIsSubset](../wiki/Pdf.Function.assertIsSubset)
- [assertMultiple](../wiki/Pdf.Function.assertMultiple)
- [assertOrUndefined](../wiki/Pdf.Function.assertOrUndefined)
- [assertPositive](../wiki/Pdf.Function.assertPositive)
- [assertRange](../wiki/Pdf.Function.assertRange)
- [assertRangeOrUndefined](../wiki/Pdf.Function.assertRangeOrUndefined)
- [backtick](../wiki/Pdf.Function.backtick)
- [beginMarkedContent](../wiki/Pdf.Function.beginMarkedContent)
- [beginText](../wiki/Pdf.Function.beginText)
- [breakTextIntoLines](../wiki/Pdf.Function.breakTextIntoLines)
- [byAscendingId](../wiki/Pdf.Function.byAscendingId)
- [byteArrayToHexString](../wiki/Pdf.Function.byteArrayToHexString)
- [bytesFor](../wiki/Pdf.Function.bytesFor)
- [canBeConvertedToUint8Array](../wiki/Pdf.Function.canBeConvertedToUint8Array)
- [charAtIndex](../wiki/Pdf.Function.charAtIndex)
- [charFromCode](../wiki/Pdf.Function.charFromCode)
- [charFromHexCode](../wiki/Pdf.Function.charFromHexCode)
- [charSplit](../wiki/Pdf.Function.charSplit)
- [cleanText](../wiki/Pdf.Function.cleanText)
- [clip](../wiki/Pdf.Function.clip)
- [clipEvenOdd](../wiki/Pdf.Function.clipEvenOdd)
- [closePath](../wiki/Pdf.Function.closePath)
- [cmyk](../wiki/Pdf.Function.cmyk)
- [colorString](../wiki/Pdf.Function.colorString)
- [colorToComponents](../wiki/Pdf.Function.colorToComponents)
- [componentsToColor](../wiki/Pdf.Function.componentsToColor)
- [concatTransformationMatrix](../wiki/Pdf.Function.concatTransformationMatrix)
- [copyStringIntoBuffer](../wiki/Pdf.Function.copyStringIntoBuffer)
- [createPDFAcroField](../wiki/Pdf.Function.createPDFAcroField)
- [createPDFAcroFields](../wiki/Pdf.Function.createPDFAcroFields)
- [createTypeErrorMsg](../wiki/Pdf.Function.createTypeErrorMsg)
- [createValueErrorMsg](../wiki/Pdf.Function.createValueErrorMsg)
- [decodeFromBase64](../wiki/Pdf.Function.decodeFromBase64)
- [decodeFromBase64DataUri](../wiki/Pdf.Function.decodeFromBase64DataUri)
- [decodePDFRawStream](../wiki/Pdf.Function.decodePDFRawStream)
- [degrees](../wiki/Pdf.Function.degrees)
- [degreesToRadians](../wiki/Pdf.Function.degreesToRadians)
- [drawButton](../wiki/Pdf.Function.drawButton)
- [drawCheckBox](../wiki/Pdf.Function.drawCheckBox)
- [drawCheckMark](../wiki/Pdf.Function.drawCheckMark)
- [drawEllipse](../wiki/Pdf.Function.drawEllipse)
- [drawImage](../wiki/Pdf.Function.drawImage)
- [drawLine](../wiki/Pdf.Function.drawLine)
- [drawLinesOfText](../wiki/Pdf.Function.drawLinesOfText)
- [drawObject](../wiki/Pdf.Function.drawObject)
- [drawOptionList](../wiki/Pdf.Function.drawOptionList)
- [drawPage](../wiki/Pdf.Function.drawPage)
- [drawRadioButton](../wiki/Pdf.Function.drawRadioButton)
- [drawRectangle](../wiki/Pdf.Function.drawRectangle)
- [drawSvgPath](../wiki/Pdf.Function.drawSvgPath)
- [drawText](../wiki/Pdf.Function.drawText)
- [drawTextField](../wiki/Pdf.Function.drawTextField)
- [drawTextLines](../wiki/Pdf.Function.drawTextLines)
- [encodeToBase64](../wiki/Pdf.Function.encodeToBase64)
- [endMarkedContent](../wiki/Pdf.Function.endMarkedContent)
- [endPath](../wiki/Pdf.Function.endPath)
- [endText](../wiki/Pdf.Function.endText)
- [error](../wiki/Pdf.Function.error)
- [escapeRegExp](../wiki/Pdf.Function.escapeRegExp)
- [fill](../wiki/Pdf.Function.fill)
- [fillAndStroke](../wiki/Pdf.Function.fillAndStroke)
- [fillEvenOdd](../wiki/Pdf.Function.fillEvenOdd)
- [findLastMatch](../wiki/Pdf.Function.findLastMatch)
- [getType](../wiki/Pdf.Function.getType)
- [grayscale](../wiki/Pdf.Function.grayscale)
- [hasSurrogates](../wiki/Pdf.Function.hasSurrogates)
- [hasUtf16BOM](../wiki/Pdf.Function.hasUtf16BOM)
- [highSurrogate](../wiki/Pdf.Function.highSurrogate)
- [isArrayEqual](../wiki/Pdf.Function.isArrayEqual)
- [isNewlineChar](../wiki/Pdf.Function.isNewlineChar)
- [isStandardFont](../wiki/Pdf.Function.isStandardFont)
- [isType](../wiki/Pdf.Function.isType)
- [isWithinBMP](../wiki/Pdf.Function.isWithinBMP)
- [last](../wiki/Pdf.Function.last)
- [layoutCombedText](../wiki/Pdf.Function.layoutCombedText)
- [layoutMultilineText](../wiki/Pdf.Function.layoutMultilineText)
- [layoutSinglelineText](../wiki/Pdf.Function.layoutSinglelineText)
- [lineSplit](../wiki/Pdf.Function.lineSplit)
- [lineTo](../wiki/Pdf.Function.lineTo)
- [lowSurrogate](../wiki/Pdf.Function.lowSurrogate)
- [mergeIntoTypedArray](../wiki/Pdf.Function.mergeIntoTypedArray)
- [mergeLines](../wiki/Pdf.Function.mergeLines)
- [mergeUint8Arrays](../wiki/Pdf.Function.mergeUint8Arrays)
- [moveText](../wiki/Pdf.Function.moveText)
- [moveTo](../wiki/Pdf.Function.moveTo)
- [nextLine](../wiki/Pdf.Function.nextLine)
- [normalizeAppearance](../wiki/Pdf.Function.normalizeAppearance)
- [numberToString](../wiki/Pdf.Function.numberToString)
- [padStart](../wiki/Pdf.Function.padStart)
- [parseDate](../wiki/Pdf.Function.parseDate)
- [pdfDocEncodingDecode](../wiki/Pdf.Function.pdfDocEncodingDecode)
- [pluckIndices](../wiki/Pdf.Function.pluckIndices)
- [popGraphicsState](../wiki/Pdf.Function.popGraphicsState)
- [pushGraphicsState](../wiki/Pdf.Function.pushGraphicsState)
- [radians](../wiki/Pdf.Function.radians)
- [radiansToDegrees](../wiki/Pdf.Function.radiansToDegrees)
- [range](../wiki/Pdf.Function.range)
- [rectangle](../wiki/Pdf.Function.rectangle)
- [rectanglesAreEqual](../wiki/Pdf.Function.rectanglesAreEqual)
- [reduceRotation](../wiki/Pdf.Function.reduceRotation)
- [restoreDashPattern](../wiki/Pdf.Function.restoreDashPattern)
- [reverseArray](../wiki/Pdf.Function.reverseArray)
- [rgb](../wiki/Pdf.Function.rgb)
- [rotateAndSkewTextDegreesAndTranslate](../wiki/Pdf.Function.rotateAndSkewTextDegreesAndTranslate)
- [rotateAndSkewTextRadiansAndTranslate](../wiki/Pdf.Function.rotateAndSkewTextRadiansAndTranslate)
- [rotateDegrees](../wiki/Pdf.Function.rotateDegrees)
- [rotateInPlace](../wiki/Pdf.Function.rotateInPlace)
- [rotateRadians](../wiki/Pdf.Function.rotateRadians)
- [rotateRectangle](../wiki/Pdf.Function.rotateRectangle)
- [scale](../wiki/Pdf.Function.scale)
- [setCharacterSpacing](../wiki/Pdf.Function.setCharacterSpacing)
- [setCharacterSqueeze](../wiki/Pdf.Function.setCharacterSqueeze)
- [setDashPattern](../wiki/Pdf.Function.setDashPattern)
- [setFillingCmykColor](../wiki/Pdf.Function.setFillingCmykColor)
- [setFillingColor](../wiki/Pdf.Function.setFillingColor)
- [setFillingGrayscaleColor](../wiki/Pdf.Function.setFillingGrayscaleColor)
- [setFillingRgbColor](../wiki/Pdf.Function.setFillingRgbColor)
- [setFontAndSize](../wiki/Pdf.Function.setFontAndSize)
- [setGraphicsState](../wiki/Pdf.Function.setGraphicsState)
- [setLineCap](../wiki/Pdf.Function.setLineCap)
- [setLineHeight](../wiki/Pdf.Function.setLineHeight)
- [setLineJoin](../wiki/Pdf.Function.setLineJoin)
- [setLineWidth](../wiki/Pdf.Function.setLineWidth)
- [setStrokingCmykColor](../wiki/Pdf.Function.setStrokingCmykColor)
- [setStrokingColor](../wiki/Pdf.Function.setStrokingColor)
- [setStrokingGrayscaleColor](../wiki/Pdf.Function.setStrokingGrayscaleColor)
- [setStrokingRgbColor](../wiki/Pdf.Function.setStrokingRgbColor)
- [setTextMatrix](../wiki/Pdf.Function.setTextMatrix)
- [setTextRenderingMode](../wiki/Pdf.Function.setTextRenderingMode)
- [setTextRise](../wiki/Pdf.Function.setTextRise)
- [setWordSpacing](../wiki/Pdf.Function.setWordSpacing)
- [showText](../wiki/Pdf.Function.showText)
- [singleQuote](../wiki/Pdf.Function.singleQuote)
- [sizeInBytes](../wiki/Pdf.Function.sizeInBytes)
- [skewDegrees](../wiki/Pdf.Function.skewDegrees)
- [skewRadians](../wiki/Pdf.Function.skewRadians)
- [sortedUniq](../wiki/Pdf.Function.sortedUniq)
- [square](../wiki/Pdf.Function.square)
- [stringAsByteArray](../wiki/Pdf.Function.stringAsByteArray)
- [stroke](../wiki/Pdf.Function.stroke)
- [sum](../wiki/Pdf.Function.sum)
- [toCharCode](../wiki/Pdf.Function.toCharCode)
- [toCodePoint](../wiki/Pdf.Function.toCodePoint)
- [toDegrees](../wiki/Pdf.Function.toDegrees)
- [toHexString](../wiki/Pdf.Function.toHexString)
- [toHexStringOfMinLength](../wiki/Pdf.Function.toHexStringOfMinLength)
- [toRadians](../wiki/Pdf.Function.toRadians)
- [toUint8Array](../wiki/Pdf.Function.toUint8Array)
- [translate](../wiki/Pdf.Function.translate)
- [typedArrayFor](../wiki/Pdf.Function.typedArrayFor)
- [utf16Decode](../wiki/Pdf.Function.utf16Decode)
- [utf16Encode](../wiki/Pdf.Function.utf16Encode)
- [utf8Encode](../wiki/Pdf.Function.utf8Encode)
- [values](../wiki/Pdf.Function.values)
- [waitForTick](../wiki/Pdf.Function.waitForTick)
