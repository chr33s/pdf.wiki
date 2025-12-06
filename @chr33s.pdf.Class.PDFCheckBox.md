[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFCheckBox

# Class: PDFCheckBox

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:30](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L30)

Represents a check box field of a [[PDFForm]].

[[PDFCheckBox]] fields are interactive boxes that users can click with their
mouse. This type of [[PDFField]] has two states: `on` and `off`. The purpose
of a check box is to enable users to select from one or more options, where
each option is represented by a single check box. Check boxes are typically
square in shape and display a check mark when they are in the `on` state.

## Extends

- [`PDFField`](../wiki/@chr33s.pdf.Class.PDFField)

## Properties

### acroField

> `readonly` **acroField**: [`PDFAcroCheckBox`](../wiki/@chr33s.pdf.Class.PDFAcroCheckBox)

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:46](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L46)

The low-level PDFAcroCheckBox wrapped by this check box.

#### Overrides

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`acroField`](../wiki/@chr33s.pdf.Class.PDFField#acrofield)

***

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:84](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L84)

The document to which this field belongs.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`doc`](../wiki/@chr33s.pdf.Class.PDFField#doc)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:81](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L81)

The unique reference assigned to this field within the document.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`ref`](../wiki/@chr33s.pdf.Class.PDFField#ref)

## Methods

### addToPage()

> **addToPage**(`page`, `options?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:141](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L141)

Show this check box on the specified page. For example:
```js
const helvetica = await pdfDoc.embedFont(StandardFonts.Helvetica)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const checkBox = form.createCheckBox('some.checkBox.field')

checkBox.addToPage(page, {
  x: 50,
  y: 75,
  width: 25,
  height: 25,
  textColor: rgb(1, 0, 0),
  backgroundColor: rgb(0, 1, 0),
  borderColor: rgb(0, 0, 1),
  borderWidth: 2,
  rotate: degrees(90),
})
```
This will create a new widget for this check box field.

#### Parameters

##### page

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The page to which this check box widget should be added.

##### options?

`FieldAppearanceOptions`

The options to be used when adding this check box widget.

#### Returns

`Promise`\<`void`\>

***

### check()

> **check**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:75](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L75)

Mark this check box. This operation is analogous to a human user clicking
a check box to fill it in a PDF reader. This method will update the
underlying state of the check box field to indicate it has been selected.
PDF libraries and readers will be able to extract this value from the
saved document and determine that it was selected.

For example:
```js
const checkBox = form.getCheckBox('some.checkBox.field')
checkBox.check()
```

This method will mark this check box as dirty, causing its appearance
streams to be updated when either [[PDFDocument.save]] or
[[PDFForm.updateFieldAppearances]] is called. The updated appearance
streams will display a check mark inside the widgets of this check box
field.

#### Returns

`void`

***

### createImageAppearanceStream()

> `protected` **createImageAppearanceStream**(`widget`, `image`, `alignment`): [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:417](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L417)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:261](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L261)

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

> **defaultUpdateAppearances**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:210](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L210)

Update the appearance streams for each of this check box's widgets using
the default appearance provider for check boxes. For example:
```js
const checkBox = form.getCheckBox('some.checkBox.field')
checkBox.defaultUpdateAppearances()
```

#### Returns

`void`

#### Overrides

`PDFField.defaultUpdateAppearances`

***

### disableExporting()

> **disableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:235](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L235)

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

### disableReadOnly()

> **disableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:158](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L158)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:196](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L196)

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

### enableExporting()

> **enableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:223](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L223)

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

### enableReadOnly()

> **enableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:146](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L146)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:184](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L184)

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

### getName()

> **getName**(): `string`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:116](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L116)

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

### isChecked()

> **isChecked**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:111](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L111)

Returns `true` if this check box is selected (either by a human user via
a PDF reader, or else programmatically via software). For example:
```js
const checkBox = form.getCheckBox('some.checkBox.field')
if (checkBox.isChecked()) console.log('check box is selected')
```

#### Returns

`boolean`

Whether or not this check box is selected.

***

### isDirty()

> `protected` **isDirty**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:257](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L257)

#### Returns

`boolean`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`isDirty`](../wiki/@chr33s.pdf.Class.PDFField#isdirty)

***

### isExported()

> **isExported**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:211](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L211)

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

### isReadOnly()

> **isReadOnly**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:131](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L131)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:172](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L172)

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

### markAsClean()

> `protected` **markAsClean**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:253](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L253)

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`markAsClean`](../wiki/@chr33s.pdf.Class.PDFField#markasclean)

***

### markAsDirty()

> `protected` **markAsDirty**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:249](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L249)

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`markAsDirty`](../wiki/@chr33s.pdf.Class.PDFField#markasdirty)

***

### needsAppearancesUpdate()

> **needsAppearancesUpdate**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:188](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L188)

Returns `true` if any of this check box's widgets do not have an
appearance stream for its current state. For example:
```js
const checkBox = form.getCheckBox('some.checkBox.field')
if (checkBox.needsAppearancesUpdate()) console.log('Needs update')
```

#### Returns

`boolean`

Whether or not this check box needs an appearance update.

#### Overrides

`PDFField.needsAppearancesUpdate`

***

### uncheck()

> **uncheck**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:97](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L97)

Clears this check box. This operation is analogous to a human user clicking
a check box to unmark it in a PDF reader. This method will update the
underlying state of the check box field to indicate it has been deselected.
PDF libraries and readers will be able to extract this value from the
saved document and determine that it was not selected.

For example:
```js
const checkBox = form.getCheckBox('some.checkBox.field')
checkBox.uncheck()
```

This method will mark this check box as dirty. See [[PDFCheckBox.check]]
for more details about what this means.

#### Returns

`void`

***

### updateAppearances()

> **updateAppearances**(`provider?`): `void`

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:231](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L231)

Update the appearance streams for each of this check box's widgets using
the given appearance provider. If no `provider` is passed, the default
appearance provider for check boxs will be used. For example:
```js
const checkBox = form.getCheckBox('some.checkBox.field')
checkBox.updateAppearances((field, widget) => {
  ...
  return {
    normal: { on: drawCheckBox(...), off: drawCheckBox(...) },
    down: { on: drawCheckBox(...), off: drawCheckBox(...) },
  }
})
```

#### Parameters

##### provider?

`CheckBoxAppearanceProvider`

Optionally, the appearance provider to be used for
                generating the contents of the appearance streams.

#### Returns

`void`

***

### updateOnOffWidgetAppearance()

> `protected` **updateOnOffWidgetAppearance**(`widget`, `onValue`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:336](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L336)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:348](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L348)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:324](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-field.ts#L324)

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

> `static` **of**(`acroCheckBox`, `ref`, `doc`): `PDFCheckBox`

Defined in: [packages/pdf/src/api/form/pdf-check-box.ts:42](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/pdf/src/api/form/pdf-check-box.ts#L42)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFForm.getCheckBox]] method, which will create an
> instance of [[PDFCheckBox]] for you.

Create an instance of [[PDFCheckBox]] from an existing acroCheckBox and ref

#### Parameters

##### acroCheckBox

[`PDFAcroCheckBox`](../wiki/@chr33s.pdf.Class.PDFAcroCheckBox)

The underlying `PDFAcroCheckBox` for this check box.

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The unique reference for this check box.

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

The document to which this check box will belong.

#### Returns

`PDFCheckBox`
