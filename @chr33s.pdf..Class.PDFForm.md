[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFForm

# Class: PDFForm

Defined in: [packages/pdf/src/api/form/pdf-form.ts:56](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L56)

Represents the interactive form of a [[PDFDocument]].

Interactive forms (sometimes called _AcroForms_) are collections of fields
designed to gather information from a user. A PDF document may contains any
number of fields that appear on various pages, all of which make up a single,
global interactive form spanning the entire document. This means that
instances of [[PDFDocument]] shall contain at most one [[PDFForm]].

The fields of an interactive form are represented by [[PDFField]] instances.

## Properties

### acroForm

> `readonly` **acroForm**: [`PDFAcroForm`](../wiki/@chr33s.pdf..Class.PDFAcroForm)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:68](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L68)

The low-level PDFAcroForm wrapped by this form.

***

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:71](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L71)

The document to which this form belongs.

## Methods

### createButton()

> **createButton**(`name`): [`PDFButton`](../wiki/@chr33s.pdf..Class.PDFButton)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:329](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L329)

Create a new button field in this [[PDFForm]] with the given name.
For example:
```js
const font = await pdfDoc.embedFont(StandardFonts.Helvetica)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const button = form.createButton('cool.new.button')

button.addToPage('Do Stuff', font, page)
```
An error will be thrown if a field already exists with the provided name.

#### Parameters

##### name

`string`

#### Returns

[`PDFButton`](../wiki/@chr33s.pdf..Class.PDFButton)

The new button field.

***

### createCheckBox()

> **createCheckBox**(`name`): [`PDFCheckBox`](../wiki/@chr33s.pdf..Class.PDFCheckBox)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:358](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L358)

Create a new check box field in this [[PDFForm]] with the given name.
For example:
```js
const font = await pdfDoc.embedFont(StandardFonts.Helvetica)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const checkBox = form.createCheckBox('cool.new.checkBox')

checkBox.addToPage(page)
```
An error will be thrown if a field already exists with the provided name.

#### Parameters

##### name

`string`

#### Returns

[`PDFCheckBox`](../wiki/@chr33s.pdf..Class.PDFCheckBox)

The new check box field.

***

### createDropdown()

> **createDropdown**(`name`): [`PDFDropdown`](../wiki/@chr33s.pdf..Class.PDFDropdown)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:387](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L387)

Create a new dropdown field in this [[PDFForm]] with the given name.
For example:
```js
const font = await pdfDoc.embedFont(StandardFonts.Helvetica)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const dropdown = form.createDropdown('cool.new.dropdown')

dropdown.addToPage(font, page)
```
An error will be thrown if a field already exists with the provided name.

#### Parameters

##### name

`string`

#### Returns

[`PDFDropdown`](../wiki/@chr33s.pdf..Class.PDFDropdown)

The new dropdown field.

***

### createOptionList()

> **createOptionList**(`name`): [`PDFOptionList`](../wiki/@chr33s.pdf..Class.PDFOptionList)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:416](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L416)

Create a new option list field in this [[PDFForm]] with the given name.
For example:
```js
const font = await pdfDoc.embedFont(StandardFonts.Helvetica)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const optionList = form.createOptionList('cool.new.optionList')

optionList.addToPage(font, page)
```
An error will be thrown if a field already exists with the provided name.

#### Parameters

##### name

`string`

#### Returns

[`PDFOptionList`](../wiki/@chr33s.pdf..Class.PDFOptionList)

The new option list field.

***

### createRadioGroup()

> **createRadioGroup**(`name`): [`PDFRadioGroup`](../wiki/@chr33s.pdf..Class.PDFRadioGroup)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:446](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L446)

Create a new radio group field in this [[PDFForm]] with the given name.
For example:
```js
const font = await pdfDoc.embedFont(StandardFonts.Helvetica)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const radioGroup = form.createRadioGroup('cool.new.radioGroup')

radioGroup.addOptionToPage('is-dog', page, { y: 0 })
radioGroup.addOptionToPage('is-cat', page, { y: 75 })
```
An error will be thrown if a field already exists with the provided name.

#### Parameters

##### name

`string`

#### Returns

[`PDFRadioGroup`](../wiki/@chr33s.pdf..Class.PDFRadioGroup)

The new radio group field.

***

### createTextField()

> **createTextField**(`name`): [`PDFTextField`](../wiki/@chr33s.pdf..Class.PDFTextField)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:475](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L475)

Create a new text field in this [[PDFForm]] with the given name.
For example:
```js
const font = await pdfDoc.embedFont(StandardFonts.Helvetica)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const textField = form.createTextField('cool.new.textField')

textField.addToPage(font, page)
```
An error will be thrown if a field already exists with the provided name.

#### Parameters

##### name

`string`

#### Returns

[`PDFTextField`](../wiki/@chr33s.pdf..Class.PDFTextField)

The new radio group field.

***

### deleteXFA()

> **deleteXFA**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:116](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L116)

Disconnect the XFA data from this [[PDFForm]] (if any exists). This will
force readers to fallback to standard fields if the [[PDFDocument]]
contains any. For example:

For example:
```js
const form = pdfDoc.getForm()
form.deleteXFA()
```

#### Returns

`void`

***

### fieldIsDirty()

> **fieldIsDirty**(`fieldRef`): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:671](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L671)

Returns `true` is the specified field has been marked as dirty.
```js
const form = pdfDoc.getForm()
const field = form.getField('foo.bar')
if (form.fieldIsDirty(field.ref)) console.log('Field is dirty')
```

#### Parameters

##### fieldRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`boolean`

Whether or not the specified field is dirty.

***

### flatten()

> **flatten**(`options`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-form.ts:510](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L510)

Flatten all fields in this [[PDFForm]].

Flattening a form field will take the current appearance for each of that
field's widgets and make them part of their page's content stream. All form
fields and annotations associated are then removed. Note that once a form
has been flattened its fields can no longer be accessed or edited.

This operation is often used after filling form fields to ensure a
consistent appearance across different PDF readers and/or printers.
Another common use case is to copy a template document with form fields
into another document. In this scenario you would load the template
document, fill its fields, flatten it, and then copy its pages into the
recipient document - the filled fields will be copied over.

For example:
```js
const form = pdfDoc.getForm();
form.flatten();
```

#### Parameters

##### options

`FlattenOptions` = `...`

#### Returns

`Promise`\<`void`\>

***

### getButton()

> **getButton**(`name`): [`PDFButton`](../wiki/@chr33s.pdf..Class.PDFButton)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:191](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L191)

Get the button field in this [[PDFForm]] with the given name. For example:
```js
const form = pdfDoc.getForm()
const button = form.getButton('Page1.Foo.Button[0]')
```
An error will be thrown if no field exists with the provided name, or if
the field exists but is not a button.

#### Parameters

##### name

`string`

#### Returns

[`PDFButton`](../wiki/@chr33s.pdf..Class.PDFButton)

The button with the specified name.

***

### getCheckBox()

> **getCheckBox**(`name`): [`PDFCheckBox`](../wiki/@chr33s.pdf..Class.PDFCheckBox)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:210](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L210)

Get the check box field in this [[PDFForm]] with the given name.
For example:
```js
const form = pdfDoc.getForm()
const checkBox = form.getCheckBox('Page1.Foo.CheckBox[0]')
checkBox.check()
```
An error will be thrown if no field exists with the provided name, or if
the field exists but is not a check box.

#### Parameters

##### name

`string`

#### Returns

[`PDFCheckBox`](../wiki/@chr33s.pdf..Class.PDFCheckBox)

The check box with the specified name.

***

### getDefaultFont()

> **getDefaultFont**(): `Promise`\<[`PDFFont`](../wiki/@chr33s.pdf..Class.PDFFont)\>

Defined in: [packages/pdf/src/api/form/pdf-form.ts:676](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L676)

#### Returns

`Promise`\<[`PDFFont`](../wiki/@chr33s.pdf..Class.PDFFont)\>

***

### getDropdown()

> **getDropdown**(`name`): [`PDFDropdown`](../wiki/@chr33s.pdf..Class.PDFDropdown)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:230](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L230)

Get the dropdown field in this [[PDFForm]] with the given name.
For example:
```js
const form = pdfDoc.getForm()
const dropdown = form.getDropdown('Page1.Foo.Dropdown[0]')
const options = dropdown.getOptions()
dropdown.select(options[0])
```
An error will be thrown if no field exists with the provided name, or if
the field exists but is not a dropdown.

#### Parameters

##### name

`string`

#### Returns

[`PDFDropdown`](../wiki/@chr33s.pdf..Class.PDFDropdown)

The dropdown with the specified name.

***

### getField()

> **getField**(`name`): [`PDFField`](../wiki/@chr33s.pdf..Class.PDFField)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:174](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L174)

Get the field in this [[PDFForm]] with the given name. For example:
```js
const form = pdfDoc.getForm()
const field = form.getField('Page1.Foo.Bar[0]')
```
If no field exists with the provided name, an error will be thrown.

#### Parameters

##### name

`string`

#### Returns

[`PDFField`](../wiki/@chr33s.pdf..Class.PDFField)

The field with the specified name.

***

### getFieldMaybe()

> **getFieldMaybe**(`name`): [`PDFField`](../wiki/@chr33s.pdf..Class.PDFField) \| `undefined`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:155](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L155)

Get the field in this [[PDFForm]] with the given name. For example:
```js
const form = pdfDoc.getForm()
const field = form.getFieldMaybe('Page1.Foo.Bar[0]')
if (field) console.log('Field exists!')
```

#### Parameters

##### name

`string`

#### Returns

[`PDFField`](../wiki/@chr33s.pdf..Class.PDFField) \| `undefined`

The field with the specified name, if one exists.

***

### getFields()

> **getFields**(): [`PDFField`](../wiki/@chr33s.pdf..Class.PDFField)[]

Defined in: [packages/pdf/src/api/form/pdf-form.ts:133](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L133)

Get all fields contained in this [[PDFForm]]. For example:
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

[`PDFField`](../wiki/@chr33s.pdf..Class.PDFField)[]

An array of all fields in this form.

***

### getOptionList()

> **getOptionList**(`name`): [`PDFOptionList`](../wiki/@chr33s.pdf..Class.PDFOptionList)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:250](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L250)

Get the option list field in this [[PDFForm]] with the given name.
For example:
```js
const form = pdfDoc.getForm()
const optionList = form.getOptionList('Page1.Foo.OptionList[0]')
const options = optionList.getOptions()
optionList.select(options[0])
```
An error will be thrown if no field exists with the provided name, or if
the field exists but is not an option list.

#### Parameters

##### name

`string`

#### Returns

[`PDFOptionList`](../wiki/@chr33s.pdf..Class.PDFOptionList)

The option list with the specified name.

***

### getRadioGroup()

> **getRadioGroup**(`name`): [`PDFRadioGroup`](../wiki/@chr33s.pdf..Class.PDFRadioGroup)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:270](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L270)

Get the radio group field in this [[PDFForm]] with the given name.
For example:
```js
const form = pdfDoc.getForm()
const radioGroup = form.getRadioGroup('Page1.Foo.RadioGroup[0]')
const options = radioGroup.getOptions()
radioGroup.select(options[0])
```
An error will be thrown if no field exists with the provided name, or if
the field exists but is not a radio group.

#### Parameters

##### name

`string`

#### Returns

[`PDFRadioGroup`](../wiki/@chr33s.pdf..Class.PDFRadioGroup)

The radio group with the specified name.

***

### getSignature()

> **getSignature**(`name`): [`PDFSignature`](../wiki/@chr33s.pdf..Class.PDFSignature)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:288](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L288)

Get the signature field in this [[PDFForm]] with the given name.
For example:
```js
const form = pdfDoc.getForm()
const signature = form.getSignature('Page1.Foo.Signature[0]')
```
An error will be thrown if no field exists with the provided name, or if
the field exists but is not a signature.

#### Parameters

##### name

`string`

#### Returns

[`PDFSignature`](../wiki/@chr33s.pdf..Class.PDFSignature)

The signature with the specified name.

***

### getTextField()

> **getTextField**(`name`): [`PDFTextField`](../wiki/@chr33s.pdf..Class.PDFTextField)

Defined in: [packages/pdf/src/api/form/pdf-form.ts:307](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L307)

Get the text field in this [[PDFForm]] with the given name.
For example:
```js
const form = pdfDoc.getForm()
const textField = form.getTextField('Page1.Foo.TextField[0]')
textField.setText('Are you designed to act or to be acted upon?')
```
An error will be thrown if no field exists with the provided name, or if
the field exists but is not a text field.

#### Parameters

##### name

`string`

#### Returns

[`PDFTextField`](../wiki/@chr33s.pdf..Class.PDFTextField)

The text field with the specified name.

***

### hasXFA()

> **hasXFA**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:101](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L101)

Returns `true` if this [[PDFForm]] has XFA data. Most PDFs with form
fields do not use XFA as it is not widely supported by PDF readers.

> `pdf` does not support creation, modification, or reading of XFA
> fields.

For example:
```js
const form = pdfDoc.getForm()
if (form.hasXFA()) console.log('PDF has XFA data')
```

#### Returns

`boolean`

Whether or not this form has XFA data.

***

### markFieldAsClean()

> **markFieldAsClean**(`fieldRef`): `void`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:657](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L657)

Mark a field as dirty. This will cause its appearance streams to not be
updated by [[PDFForm.updateFieldAppearances]].
```js
const form = pdfDoc.getForm()
const field = form.getField('foo.bar')
form.markFieldAsClean(field.ref)
```

#### Parameters

##### fieldRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### markFieldAsDirty()

> **markFieldAsDirty**(`fieldRef`): `void`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:643](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L643)

Mark a field as dirty. This will cause its appearance streams to be
updated by [[PDFForm.updateFieldAppearances]].
```js
const form = pdfDoc.getForm()
const field = form.getField('foo.bar')
form.markFieldAsDirty(field.ref)
```

#### Parameters

##### fieldRef

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### removeField()

> **removeField**(`field`): `void`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:558](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L558)

Remove a field from this [[PDFForm]].

For example:
```js
const form = pdfDoc.getForm();
const ageField = form.getFields().find(x => x.getName() === 'Age');
form.removeField(ageField);
```

#### Parameters

##### field

[`PDFField`](../wiki/@chr33s.pdf..Class.PDFField)

#### Returns

`void`

***

### updateFieldAppearances()

> **updateFieldAppearances**(`font?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-form.ts:619](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L619)

Update the appearance streams for all widgets of all fields in this
[[PDFForm]]. Appearance streams will only be created for a widget if it
does not have any existing appearance streams, or the field's value has
changed (e.g. by calling [[PDFTextField.setText]] or
[[PDFDropdown.select]]).

For example:
```js
const courier = await pdfDoc.embedFont(StandardFonts.Courier)
const form = pdfDoc.getForm()
form.updateFieldAppearances(courier)
```

**IMPORTANT:** The default value for the `font` parameter is
[[StandardFonts.Helvetica]]. Note that this is a WinAnsi font. This means
that encoding errors will be thrown if any fields contain text with
characters outside the WinAnsi character set (the latin alphabet).

Embedding a custom font and passing that as the `font`
parameter allows you to generate appearance streams with non WinAnsi
characters (assuming your custom font supports them).

> **NOTE:** The [[PDFDocument.save]] method will call this method to
> update appearances automatically if a form was accessed via the
> [[PDFDocument.getForm]] method prior to saving.

#### Parameters

##### font?

[`PDFFont`](../wiki/@chr33s.pdf..Class.PDFFont)

#### Returns

`Promise`\<`void`\>

***

### of()

> `static` **of**(`acroForm`, `doc`): `PDFForm`

Defined in: [packages/pdf/src/api/form/pdf-form.ts:65](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/api/form/pdf-form.ts#L65)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFDocument.getForm]] method, which will create an
> instance of [[PDFForm]] for you.

Create an instance of [[PDFForm]] from an existing acroForm and embedder

#### Parameters

##### acroForm

[`PDFAcroForm`](../wiki/@chr33s.pdf..Class.PDFAcroForm)

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf..Class.PDFDocument)

#### Returns

`PDFForm`
