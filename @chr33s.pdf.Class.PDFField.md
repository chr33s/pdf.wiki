[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFField

# Class: PDFField

Defined in: [packages/pdf/src/api/form/pdf-field.ts:76](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L76)

Represents a field of a [[PDFForm]].

This class is effectively abstract. All fields in a [[PDFForm]] will
actually be an instance of a subclass of this class.

Note that each field in a PDF is represented by a single field object.
However, a given field object may be rendered at multiple locations within
the document (across one or more pages). The rendering of a field is
controlled by its widgets. Each widget causes its field to be displayed at a
particular location in the document.

Most of the time each field in a PDF has only a single widget, and thus is
only rendered once. However, if a field is rendered multiple times, it will
have multiple widgets - one for each location it is rendered.

This abstraction of field objects and widgets is defined in the PDF
specification and dictates how PDF files store fields and where they are
to be rendered.

## Extended by

- [`PDFButton`](../wiki/@chr33s.pdf.Class.PDFButton)
- [`PDFCheckBox`](../wiki/@chr33s.pdf.Class.PDFCheckBox)
- [`PDFDropdown`](../wiki/@chr33s.pdf.Class.PDFDropdown)
- [`PDFOptionList`](../wiki/@chr33s.pdf.Class.PDFOptionList)
- [`PDFRadioGroup`](../wiki/@chr33s.pdf.Class.PDFRadioGroup)
- [`PDFSignature`](../wiki/@chr33s.pdf.Class.PDFSignature)
- [`PDFTextField`](../wiki/@chr33s.pdf.Class.PDFTextField)

## Constructors

### Constructor

> `protected` **new PDFField**(`acroField`, `ref`, `doc`): `PDFField`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:86](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L86)

#### Parameters

##### acroField

[`PDFAcroTerminal`](../wiki/@chr33s.pdf.Class.PDFAcroTerminal)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

#### Returns

`PDFField`

## Properties

### acroField

> `readonly` **acroField**: [`PDFAcroTerminal`](../wiki/@chr33s.pdf.Class.PDFAcroTerminal)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:78](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L78)

The low-level PDFAcroTerminal wrapped by this field.

***

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:84](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L84)

The document to which this field belongs.

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:81](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L81)

The unique reference assigned to this field within the document.

## Methods

### createImageAppearanceStream()

> `protected` **createImageAppearanceStream**(`widget`, `image`, `alignment`): [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:417](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L417)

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

***

### createWidget()

> `protected` **createWidget**(`options`): [`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:261](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L261)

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

***

### disableExporting()

> **disableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:235](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L235)

Indicate that this field's value should **not** be exported when the form
is submitted in a PDF reader. For example:
```js
const field = form.getField('some.field')
field.disableExporting()
```

#### Returns

`void`

***

### disableReadOnly()

> **disableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:158](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L158)

Allow users to interact with this field and change its value in PDF
readers via mouse and keyboard input. For example:
```js
const field = form.getField('some.field')
field.disableReadOnly()
```

#### Returns

`void`

***

### disableRequired()

> **disableRequired**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:196](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L196)

Do not require this field to have a value when the form is submitted.
For example:
```js
const field = form.getField('some.field')
field.disableRequired()
```

#### Returns

`void`

***

### enableExporting()

> **enableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:223](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L223)

Indicate that this field's value should be exported when the form is
submitted in a PDF reader. For example:
```js
const field = form.getField('some.field')
field.enableExporting()
```

#### Returns

`void`

***

### enableReadOnly()

> **enableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:146](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L146)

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

***

### enableRequired()

> **enableRequired**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:184](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L184)

Require this field to have a value when the form is submitted.
For example:
```js
const field = form.getField('some.field')
field.enableRequired()
```

#### Returns

`void`

***

### getName()

> **getName**(): `string`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:116](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L116)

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

***

### isDirty()

> `protected` **isDirty**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:257](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L257)

#### Returns

`boolean`

***

### isExported()

> **isExported**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:211](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L211)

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

***

### isReadOnly()

> **isReadOnly**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:131](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L131)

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

***

### isRequired()

> **isRequired**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:172](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L172)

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

***

### markAsClean()

> `protected` **markAsClean**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:253](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L253)

#### Returns

`void`

***

### markAsDirty()

> `protected` **markAsDirty**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:249](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L249)

#### Returns

`void`

***

### updateOnOffWidgetAppearance()

> `protected` **updateOnOffWidgetAppearance**(`widget`, `onValue`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:336](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L336)

#### Parameters

##### widget

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

##### onValue

[`PDFName`](../wiki/@chr33s.pdf.Class.PDFName)

##### \_\_namedParameters

[`AppearanceMapping`](../wiki/@chr33s.pdf.TypeAlias.AppearanceMapping)\<\{ `off`: [`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]; `on`: [`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]; \}\>

#### Returns

`void`

***

### updateWidgetAppearances()

> `protected` **updateWidgetAppearances**(`widget`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:348](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L348)

#### Parameters

##### widget

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

##### \_\_namedParameters

[`AppearanceMapping`](../wiki/@chr33s.pdf.TypeAlias.AppearanceMapping)\<[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef) \| [`PDFDict`](../wiki/@chr33s.pdf.Class.PDFDict)\>

#### Returns

`void`

***

### updateWidgetAppearanceWithFont()

> `protected` **updateWidgetAppearanceWithFont**(`widget`, `font`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:324](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/pdf/src/api/form/pdf-field.ts#L324)

#### Parameters

##### widget

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf.Class.PDFWidgetAnnotation)

##### font

[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)

##### \_\_namedParameters

[`AppearanceMapping`](../wiki/@chr33s.pdf.TypeAlias.AppearanceMapping)\<[`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]\>

#### Returns

`void`
