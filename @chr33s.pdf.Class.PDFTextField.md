[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFTextField

# Class: PDFTextField

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:46](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L46)

Represents a text field of a [[PDFForm]].

[[PDFTextField]] fields are boxes that display text entered by the user. The
purpose of a text field is to enable users to enter text or view text values
in the document prefilled by software. Users can click on a text field and
input text via their keyboard. Some text fields allow multiple lines of text
to be entered (see [[PDFTextField.isMultiline]]).

## Extends

- [`PDFField`](../wiki/@chr33s.pdf.Class.PDFField)

## Properties

### acroField

> `readonly` **acroField**: [`PDFAcroText`](../wiki/@chr33s.pdf.Class.PDFAcroText)

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:62](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L62)

The low-level PDFAcroText wrapped by this text field.

#### Overrides

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`acroField`](../wiki/@chr33s.pdf.Class.PDFField#acrofield)

***

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:84](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L84)

The document to which this field belongs.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`doc`](../wiki/@chr33s.pdf.Class.PDFField#doc)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:81](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L81)

The unique reference assigned to this field within the document.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`ref`](../wiki/@chr33s.pdf.Class.PDFField#ref)

## Methods

### addToPage()

> **addToPage**(`page`, `options?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:703](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L703)

Show this text field on the specified page. For example:
```js
const ubuntuFont = await pdfDoc.embedFont(ubuntuFontBytes)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const textField = form.createTextField('best.gundam')
textField.setText('Exia')

textField.addToPage(page, {
  x: 50,
  y: 75,
  width: 200,
  height: 100,
  textColor: rgb(1, 0, 0),
  backgroundColor: rgb(0, 1, 0),
  borderColor: rgb(0, 0, 1),
  borderWidth: 2,
  rotate: degrees(90),
  font: ubuntuFont,
})
```
This will create a new widget for this text field.

#### Parameters

##### page

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The page to which this text field widget should be added.

##### options?

`FieldAppearanceOptions`

The options to be used when adding this text field widget.

#### Returns

`Promise`\<`void`\>

***

### createImageAppearanceStream()

> `protected` **createImageAppearanceStream**(`widget`, `image`, `alignment`): [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:417](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L417)

Create a FormXObject of the supplied image and add it to context.
The FormXObject size is calculated based on the widget (including
the alignment).

#### Parameters

##### widget

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

The widget that should display the image.

##### image

[`PDFImage`](../wiki/@chr33s.pdf.Class.PDFImage)

The image that should be displayed.

##### alignment

[`ImageAlignment`](../wiki/@chr33s.pdf.TypeAlias.ImageAlignment)

The alignment of the image.

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The ref for the FormXObject that was added to the context.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`createImageAppearanceStream`](../wiki/@chr33s.pdf.Class.PDFField#createimageappearancestream)

***

### createWidget()

> `protected` **createWidget**(`options`): [`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:261](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L261)

#### Parameters

##### options

###### backgroundColor?

[`Color`](../wiki/@chr33s.pdf.TypeAlias.Color)

###### borderColor?

[`Color`](../wiki/@chr33s.pdf.TypeAlias.Color)

###### borderWidth

`number`

###### caption?

`string`

###### height

`number`

###### hidden?

`boolean`

###### page?

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

###### rotate

[`Rotation`](../wiki/@chr33s.pdf.TypeAlias.Rotation)

###### textColor?

[`Color`](../wiki/@chr33s.pdf.TypeAlias.Color)

###### width

`number`

###### x

`number`

###### y

`number`

#### Returns

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`createWidget`](../wiki/@chr33s.pdf.Class.PDFField#createwidget)

***

### defaultUpdateAppearances()

> **defaultUpdateAppearances**(`font`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:773](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L773)

Update the appearance streams for each of this text field's widgets using
the default appearance provider for text fields. For example:
```js
const helvetica = await pdfDoc.embedFont(StandardFonts.Helvetica)
const textField = form.getTextField('some.text.field')
textField.defaultUpdateAppearances(helvetica)
```

#### Parameters

##### font

[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)

The font to be used for creating the appearance streams.

#### Returns

`Promise`\<`void`\>

#### Overrides

`PDFField.defaultUpdateAppearances`

***

### disableCombing()

> **disableCombing**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:627](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L627)

Turn off combing for this text field. For example:
```js
const textField = form.getTextField('some.text.field')
textField.disableCombing()
```
See [[PDFTextField.isCombed]] and [[PDFTextField.enableCombing]] for more
information about what combing is.

This method will mark this text field as dirty. See
[[PDFTextField.setText]] for more details about what this means.

#### Returns

`void`

***

### disableExporting()

> **disableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:235](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L235)

Indicate that this field's value should **not** be exported when the form
is submitted in a PDF reader. For example:
```js
const field = form.getField('some.field')
field.disableExporting()
```

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`disableExporting`](../wiki/@chr33s.pdf.Class.PDFField#disableexporting)

***

### disableFileSelection()

> **disableFileSelection**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:467](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L467)

Indicate that this text field is **not** intended to store a file path.
For example:
```js
const textField = form.getTextField('some.text.field')
textField.disableFileSelection()
```

#### Returns

`void`

***

### disableMultiline()

> **disableMultiline**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:379](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L379)

Display each line of text on the same line when this field is displayed
in a PDF reader. For example:
```js
const textField = form.getTextField('some.text.field')
textField.disableMultiline()
```
This method will mark this text field as dirty. See
[[PDFTextField.setText]] for more details about what this means.

#### Returns

`void`

***

### disablePassword()

> **disablePassword**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:428](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L428)

Indicate that this text field is **not** intended for storing a secure
password. For example:
```js
const textField = form.getTextField('some.text.field')
textField.disablePassword()
```

#### Returns

`void`

***

### disableReadOnly()

> **disableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:158](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L158)

Allow users to interact with this field and change its value in PDF
readers via mouse and keyboard input. For example:
```js
const field = form.getField('some.field')
field.disableReadOnly()
```

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`disableReadOnly`](../wiki/@chr33s.pdf.Class.PDFField#disablereadonly)

***

### disableRequired()

> **disableRequired**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:196](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L196)

Do not require this field to have a value when the form is submitted.
For example:
```js
const field = form.getField('some.field')
field.disableRequired()
```

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`disableRequired`](../wiki/@chr33s.pdf.Class.PDFField#disablerequired)

***

### disableRichFormatting()

> **disableRichFormatting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:672](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L672)

Indicate that this is a standard text field that does not XFA data (rich
text). For example:
```js
const textField = form.getTextField('some.text.field')
textField.disableRichFormatting()
```

#### Returns

`void`

***

### disableScrolling()

> **disableScrolling**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:546](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L546)

Do not allow PDF readers to present a scroll bar to the user when the
contents of this text field do not fit within its view bounds. For example:
```js
const textField = form.getTextField('some.text.field')
textField.disableScrolling()
```

#### Returns

`void`

***

### disableSpellChecking()

> **disableSpellChecking**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:505](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L505)

Do not allow PDF readers to spell check the text entered in this field.
For example:
```js
const textField = form.getTextField('some.text.field')
textField.disableSpellChecking()
```

#### Returns

`void`

***

### enableCombing()

> **enableCombing**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:600](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L600)

Split this field into `n` equal size cells with one character in each
(where `n` is equal to the max length of the text field). This will cause
all characters in the field to be displayed an equal distance apart from
one another. For example:
```js
const textField = form.getTextField('some.text.field')
textField.enableCombing()
```

In addition to calling this method, text fields must have a max length
defined in order to be combed (see [[PDFTextField.setMaxLength]]).

This method will also call the following three methods internally:
* [[PDFTextField.disableMultiline]]
* [[PDFTextField.disablePassword]]
* [[PDFTextField.disableFileSelection]]

This method will mark this text field as dirty. See
[[PDFTextField.setText]] for more details about what this means.

#### Returns

`void`

***

### enableExporting()

> **enableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:223](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L223)

Indicate that this field's value should be exported when the form is
submitted in a PDF reader. For example:
```js
const field = form.getField('some.field')
field.enableExporting()
```

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`enableExporting`](../wiki/@chr33s.pdf.Class.PDFField#enableexporting)

***

### enableFileSelection()

> **enableFileSelection**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:455](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L455)

Indicate that this text field is intended to store a file path. The
contents of the file stored at that path should be submitted as the value
of the field. For example:
```js
const textField = form.getTextField('some.text.field')
textField.enableFileSelection()
```

#### Returns

`void`

***

### enableMultiline()

> **enableMultiline**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:364](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L364)

Display each line of text on a new line when this field is displayed in a
PDF reader. For example:
```js
const textField = form.getTextField('some.text.field')
textField.enableMultiline()
```
This method will mark this text field as dirty. See
[[PDFTextField.setText]] for more details about what this means.

#### Returns

`void`

***

### enablePassword()

> **enablePassword**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:416](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L416)

Indicate that this text field is intended for storing a secure password.
For example:
```js
const textField = form.getTextField('some.text.field')
textField.enablePassword()
```
Values entered into password text fields should not be displayed on the
screen by PDF readers. Most PDF readers will display the value as
asterisks or bullets. PDF readers should never store values entered by the
user into password text fields. Similarly, applications should not
write data to a password text field.

**Please note that this method does not cause entered values to be
encrypted or secured in any way! It simply sets a flag that PDF software
and readers can access to determine the _purpose_ of this field.**

#### Returns

`void`

***

### enableReadOnly()

> **enableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:146](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L146)

Prevent PDF readers from allowing users to interact with this field or
change its value. The field will not respond to mouse or keyboard input.
For example:
```js
const field = form.getField('some.field')
field.enableReadOnly()
```
Useful for fields whose values are computed, imported from a database, or
prefilled by software before being displayed to the user.

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`enableReadOnly`](../wiki/@chr33s.pdf.Class.PDFField#enablereadonly)

***

### enableRequired()

> **enableRequired**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:184](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L184)

Require this field to have a value when the form is submitted.
For example:
```js
const field = form.getField('some.field')
field.enableRequired()
```

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`enableRequired`](../wiki/@chr33s.pdf.Class.PDFField#enablerequired)

***

### enableRichFormatting()

> **enableRichFormatting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:660](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L660)

Indicate that this field contains XFA data - or rich text. For example:
```js
const textField = form.getTextField('some.text.field')
textField.enableRichFormatting()
```
Note that `pdf` does not support reading or writing rich text fields.
Nor do most PDF readers and writers. Rich text fields are based on XFA
(XML Forms Architecture). Relatively few PDFs use rich text fields or XFA.
Unlike PDF itself, XFA is not an ISO standard. XFA has been deprecated in
PDF 2.0:
* https://en.wikipedia.org/wiki/XFA
* http://blog.pdfshareforms.com/pdf-2-0-release-bid-farewell-xfa-forms/

#### Returns

`void`

***

### enableScrolling()

> **enableScrolling**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:534](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L534)

Allow PDF readers to present a scroll bar to the user when the contents
of this text field do not fit within its view bounds. For example:
```js
const textField = form.getTextField('some.text.field')
textField.enableScrolling()
```
A horizontal scroll bar should be shown for singleline fields. A vertical
scroll bar should be shown for multiline fields.

#### Returns

`void`

***

### enableSpellChecking()

> **enableSpellChecking**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:493](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L493)

Allow PDF readers to spell check the text entered in this field.
For example:
```js
const textField = form.getTextField('some.text.field')
textField.enableSpellChecking()
```

#### Returns

`void`

***

### getAlignment()

> **getAlignment**(): [`TextAlignment`](../wiki/@chr33s.pdf.TypeAlias.TextAlignment)

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:177](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L177)

Get the alignment for this text field. This value represents the
justification of the text when it is displayed to the user in PDF readers.
There are three possible alignments: left, center, and right. For example:
```js
const textField = form.getTextField('some.text.field')
const alignment = textField.getAlignment()
if (alignment === TextAlignment.Left) console.log('Text is left justified')
if (alignment === TextAlignment.Center) console.log('Text is centered')
if (alignment === TextAlignment.Right) console.log('Text is right justified')
```

#### Returns

[`TextAlignment`](../wiki/@chr33s.pdf.TypeAlias.TextAlignment)

The alignment of this text field.

***

### getMaxLength()

> **getMaxLength**(): `number` \| `undefined`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:229](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L229)

Get the maximum length of this field. This value represents the maximum
number of characters that can be typed into this field by the user. If
this field does not have a maximum length, `undefined` is returned.
For example:
```js
const textField = form.getTextField('some.text.field')
const maxLength = textField.getMaxLength()
if (maxLength === undefined) console.log('No max length')
else console.log(`Max length is ${maxLength}`)
```

#### Returns

`number` \| `undefined`

The maximum number of characters allowed in this field, or
         `undefined` if no limit exists.

***

### getName()

> **getName**(): `string`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:116](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L116)

Get the fully qualified name of this field. For example:
```js
const fields = form.getFields()
fields.forEach(field => {
  const name = field.getName()
  console.log('Field name:', name)
})
```
Note that PDF fields are structured as a tree. Each field is the
descendent of a series of ancestor nodes all the way up to the form node,
which is always the root of the tree. Each node in the tree (except for
the form node) has a partial name. Partial names can be composed of any
unicode characters except a period (`.`). The fully qualified name of a
field is composed of the partial names of all its ancestors joined
with periods. This means that splitting the fully qualified name on
periods and taking the last element of the resulting array will give you
the partial name of a specific field.

#### Returns

`string`

The fully qualified name of this field.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`getName`](../wiki/@chr33s.pdf.Class.PDFField#getname)

***

### getText()

> **getText**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:100](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L100)

Get the text that this field contains. This text is visible to users who
view this field in a PDF reader.

For example:
```js
const textField = form.getTextField('some.text.field')
const text = textField.getText()
console.log('Text field contents:', text)
```

Note that if this text field contains no underlying value, `undefined`
will be returned. Text fields may also contain an underlying value that
is simply an empty string (`''`). This detail is largely irrelevant for
most applications. In general, you'll want to treat both cases the same
way and simply consider the text field to be empty. In either case, the
text field will appear empty to users when viewed in a PDF reader.

An error will be thrown if this is a rich text field. `pdf` does not
support reading rich text fields. Nor do most PDF readers and writers.
Rich text fields are based on XFA (XML Forms Architecture). Relatively few
PDFs use rich text fields or XFA. Unlike PDF itself, XFA is not an ISO
standard. XFA has been deprecated in PDF 2.0:
* https://en.wikipedia.org/wiki/XFA
* http://blog.pdfshareforms.com/pdf-2-0-release-bid-farewell-xfa-forms/

#### Returns

`string` \| `undefined`

The text contained in this text field.

***

### isCombed()

> **isCombed**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:569](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L569)

Returns `true` if this is a combed text field. This means that the field
is split into `n` equal size cells with one character in each (where `n`
is equal to the max length of the text field). The result is that all
characters in this field are displayed an equal distance apart from one
another. See [[PDFTextField.enableCombing]] and
[[PDFTextField.disableCombing]]. For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.isCombed()) console.log('Combing is enabled')
```
Note that in order for a text field to be combed, the following must be
true (in addition to enabling combing):
* It must not be a multiline field (see [[PDFTextField.isMultiline]])
* It must not be a password field (see [[PDFTextField.isPassword]])
* It must not be a file selector field (see [[PDFTextField.isFileSelector]])
* It must have a max length defined (see [[PDFTextField.setMaxLength]])

#### Returns

`boolean`

Whether or not this field is combed.

***

### isDirty()

> `protected` **isDirty**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:257](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L257)

#### Returns

`boolean`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`isDirty`](../wiki/@chr33s.pdf.Class.PDFField#isdirty)

***

### isExported()

> **isExported**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:211](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L211)

Returns `true` if this field's value should be exported when the form is
submitted. See [[PDFField.enableExporting]] and
[[PDFField.disableExporting]].
For example:
```js
const field = form.getField('some.field')
if (field.isExported()) console.log('Exporting is enabled')
```

#### Returns

`boolean`

Whether or not this field's value should be exported.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`isExported`](../wiki/@chr33s.pdf.Class.PDFField#isexported)

***

### isFileSelector()

> **isFileSelector**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:442](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L442)

Returns `true` if the contents of this text field represent a file path.
See [[PDFTextField.enableFileSelection]] and
[[PDFTextField.disableFileSelection]]. For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.isFileSelector()) console.log('Is a file selector')
```

#### Returns

`boolean`

Whether or not this field should contain file paths.

***

### isMultiline()

> **isMultiline**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:350](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L350)

Returns `true` if each line of text is shown on a new line when this
field is displayed in a PDF reader. The alternative is that all lines of
text are merged onto a single line when displayed. See
[[PDFTextField.enableMultiline]] and [[PDFTextField.disableMultiline]].
For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.isMultiline()) console.log('Multiline is enabled')
```

#### Returns

`boolean`

Whether or not this is a multiline text field.

***

### isPassword()

> **isPassword**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:395](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L395)

Returns `true` if this is a password text field. This means that the field
is intended for storing a secure password. See
[[PDFTextField.enablePassword]] and [[PDFTextField.disablePassword]].
For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.isPassword()) console.log('Password is enabled')
```

#### Returns

`boolean`

Whether or not this is a password text field.

***

### isReadOnly()

> **isReadOnly**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:131](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L131)

Returns `true` if this field is read only. This means that PDF readers
will not allow users to interact with the field or change its value. See
[[PDFField.enableReadOnly]] and [[PDFField.disableReadOnly]].
For example:
```js
const field = form.getField('some.field')
if (field.isReadOnly()) console.log('Read only is enabled')
```

#### Returns

`boolean`

Whether or not this is a read only field.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`isReadOnly`](../wiki/@chr33s.pdf.Class.PDFField#isreadonly)

***

### isRequired()

> **isRequired**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:172](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L172)

Returns `true` if this field must have a value when the form is submitted.
See [[PDFField.enableRequired]] and [[PDFField.disableRequired]].
For example:
```js
const field = form.getField('some.field')
if (field.isRequired()) console.log('Field is required')
```

#### Returns

`boolean`

Whether or not this field is required.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`isRequired`](../wiki/@chr33s.pdf.Class.PDFField#isrequired)

***

### isRichFormatted()

> **isRichFormatted**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:642](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L642)

Returns `true` if this text field contains rich text. See
[[PDFTextField.enableRichFormatting]] and
[[PDFTextField.disableRichFormatting]]. For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.isRichFormatted()) console.log('Rich formatting enabled')
```

#### Returns

`boolean`

Whether or not this field contains rich text.

***

### isScrollable()

> **isScrollable**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:520](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L520)

Returns `true` if PDF readers should allow the user to scroll the text
field when its contents do not fit within the field's view bounds. See
[[PDFTextField.enableScrolling]] and [[PDFTextField.disableScrolling]].
For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.isScrollable()) console.log('Scrolling is enabled')
```

#### Returns

`boolean`

Whether or not the field is scrollable in PDF readers.

***

### isSpellChecked()

> **isSpellChecked**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:481](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L481)

Returns `true` if the text entered in this field should be spell checked
by PDF readers. See [[PDFTextField.enableSpellChecking]] and
[[PDFTextField.disableSpellChecking]]. For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.isSpellChecked()) console.log('Spell checking is enabled')
```

#### Returns

`boolean`

Whether or not this field should be spell checked.

***

### markAsClean()

> `protected` **markAsClean**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:253](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L253)

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`markAsClean`](../wiki/@chr33s.pdf.Class.PDFField#markasclean)

***

### markAsDirty()

> `protected` **markAsDirty**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:249](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L249)

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`markAsDirty`](../wiki/@chr33s.pdf.Class.PDFField#markasdirty)

***

### needsAppearancesUpdate()

> **needsAppearancesUpdate**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:750](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L750)

Returns `true` if this text field has been marked as dirty, or if any of
this text field's widgets do not have an appearance stream. For example:
```js
const textField = form.getTextField('some.text.field')
if (textField.needsAppearancesUpdate()) console.log('Needs update')
```

#### Returns

`boolean`

Whether or not this text field needs an appearance update.

#### Overrides

`PDFField.needsAppearancesUpdate`

***

### removeMaxLength()

> **removeMaxLength**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:278](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L278)

Remove the maximum length for this text field. This allows any number of
characters to be typed into this field by the user. For example:
```js
const textField = form.getTextField('some.text.field')
textField.removeMaxLength()
```
Calling this method is equivalent to passing `undefined` to
[[PDFTextField.setMaxLength]].

#### Returns

`void`

***

### setAlignment()

> **setAlignment**(`alignment`): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:209](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L209)

Set the alignment for this text field. This will determine the
justification of the text when it is displayed to the user in PDF readers.
There are three possible alignments: left, center, and right. For example:
```js
const textField = form.getTextField('some.text.field')

// Text will be left justified when displayed
textField.setAlignment(TextAlignment.Left)

// Text will be centered when displayed
textField.setAlignment(TextAlignment.Center)

// Text will be right justified when displayed
textField.setAlignment(TextAlignment.Right)
```
This method will mark this text field as dirty. See
[[PDFTextField.setText]] for more details about what this means.

#### Parameters

##### alignment

[`TextAlignment`](../wiki/@chr33s.pdf.TypeAlias.TextAlignment)

The alignment for this text field.

#### Returns

`void`

***

### setFontSize()

> **setFontSize**(`fontSize`): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:332](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L332)

Set the font size for this field. Larger font sizes will result in larger
text being displayed when PDF readers render this text field. Font sizes
may be integer or floating point numbers. Supplying a negative font size
will cause this method to throw an error.

For example:
```js
const textField = form.getTextField('some.text.field')
textField.setFontSize(4)
textField.setFontSize(15.7)
```

> This method depends upon the existence of a default appearance
> (`/DA`) string. If this field does not have a default appearance string,
> or that string does not contain a font size (via the `Tf` operator),
> then this method will throw an error.

#### Parameters

##### fontSize

`number`

The font size to be used when rendering text in this field.

#### Returns

`void`

***

### setImage()

> **setImage**(`image`): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:293](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L293)

Display an image inside the bounds of this text field's widgets. For example:
```js
const pngImage = await pdfDoc.embedPng(...)
const textField = form.getTextField('some.text.field')
textField.setImage(pngImage)
```
This will update the appearances streams for each of this text field's widgets.

#### Parameters

##### image

[`PDFImage`](../wiki/@chr33s.pdf.Class.PDFImage)

The image that should be displayed.

#### Returns

`void`

***

### setMaxLength()

> **setMaxLength**(`maxLength?`): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:252](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L252)

Set the maximum length of this field. This limits the number of characters
that can be typed into this field by the user. This also limits the length
of the string that can be passed to [[PDFTextField.setText]]. This limit
can be removed by passing `undefined` as `maxLength`. For example:
```js
const textField = form.getTextField('some.text.field')

// Allow between 0 and 5 characters to be entered
textField.setMaxLength(5)

// Allow any number of characters to be entered
textField.setMaxLength(undefined)
```
This method will mark this text field as dirty. See
[[PDFTextField.setText]] for more details about what this means.

#### Parameters

##### maxLength?

`number`

The maximum number of characters allowed in this field, or
                 `undefined` to remove the limit.

#### Returns

`void`

***

### setText()

> **setText**(`text`): `void`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:146](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L146)

Set the text for this field. This operation is analogous to a human user
clicking on the text field in a PDF reader and typing in text via their
keyboard. This method will update the underlying state of the text field
to indicate what text has been set. PDF libraries and readers will be able
to extract these values from the saved document and determine what text
was set.

For example:
```js
const textField = form.getTextField('best.superhero.text.field')
textField.setText('One Punch Man')
```

This method will mark this text field as dirty, causing its appearance
streams to be updated when either [[PDFDocument.save]] or
[[PDFForm.updateFieldAppearances]] is called. The updated streams will
display the text this field contains inside the widgets of this text
field.

**IMPORTANT:** The default font used to update appearance streams is
[[StandardFonts.Helvetica]]. Note that this is a WinAnsi font. This means
that encoding errors will be thrown if this field contains text outside
the WinAnsi character set (the latin alphabet).

Embedding a custom font and passing it to
[[PDFForm.updateFieldAppearances]] or [[PDFTextField.updateAppearances]]
allows you to generate appearance streams with characters outside the
latin alphabet (assuming the custom font supports them).

If this is a rich text field, it will be converted to a standard text
field in order to set the text. `pdf` does not support writing rich
text strings. Nor do most PDF readers and writers. See
[[PDFTextField.getText]] for more information about rich text fields and
their deprecation in PDF 2.0.

#### Parameters

##### text

The text this field should contain.

`string` | `undefined`

#### Returns

`void`

***

### updateAppearances()

> **updateAppearances**(`font`, `provider?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:794](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L794)

Update the appearance streams for each of this text field's widgets using
the given appearance provider. If no `provider` is passed, the default
appearance provider for text fields will be used. For example:
```js
const helvetica = await pdfDoc.embedFont(StandardFonts.Helvetica)
const textField = form.getTextField('some.text.field')
textField.updateAppearances(helvetica, (field, widget, font) => {
  ...
  return drawTextField(...)
})
```

#### Parameters

##### font

[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)

The font to be used for creating the appearance streams.

##### provider?

`TextFieldAppearanceProvider`

Optionally, the appearance provider to be used for
                generating the contents of the appearance streams.

#### Returns

`Promise`\<`void`\>

***

### updateOnOffWidgetAppearance()

> `protected` **updateOnOffWidgetAppearance**(`widget`, `onValue`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:336](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L336)

#### Parameters

##### widget

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

##### onValue

[`PDFName`](../wiki/@chr33s.pdf.Class.PDFName)

##### \_\_namedParameters

[`AppearanceMapping`](../wiki/@chr33s.pdf.TypeAlias.AppearanceMapping)\<\{ `off`: [`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]; `on`: [`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]; \}\>

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`updateOnOffWidgetAppearance`](../wiki/@chr33s.pdf.Class.PDFField#updateonoffwidgetappearance)

***

### updateWidgetAppearances()

> `protected` **updateWidgetAppearances**(`widget`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:348](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L348)

#### Parameters

##### widget

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

##### \_\_namedParameters

[`AppearanceMapping`](../wiki/@chr33s.pdf.TypeAlias.AppearanceMapping)\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef) \| [`PDFDict`](../wiki/@chr33s.pdf.Class.PDFDict)\>

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`updateWidgetAppearances`](../wiki/@chr33s.pdf.Class.PDFField#updatewidgetappearances)

***

### updateWidgetAppearanceWithFont()

> `protected` **updateWidgetAppearanceWithFont**(`widget`, `font`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:324](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L324)

#### Parameters

##### widget

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

##### font

[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)

##### \_\_namedParameters

[`AppearanceMapping`](../wiki/@chr33s.pdf.TypeAlias.AppearanceMapping)\<[`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]\>

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`updateWidgetAppearanceWithFont`](../wiki/@chr33s.pdf.Class.PDFField#updatewidgetappearancewithfont)

***

### of()

> `static` **of**(`acroText`, `ref`, `doc`): `PDFTextField`

Defined in: [packages/pdf/src/api/form/pdf-text-field.ts:58](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-text-field.ts#L58)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFForm.getTextField]] method, which will create an
> instance of [[PDFTextField]] for you.

Create an instance of [[PDFTextField]] from an existing acroText and ref

#### Parameters

##### acroText

[`PDFAcroText`](../wiki/@chr33s.pdf.Class.PDFAcroText)

The underlying `PDFAcroText` for this text field.

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The unique reference for this text field.

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

The document to which this text field will belong.

#### Returns

`PDFTextField`
