[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFOptionList

# Class: PDFOptionList

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:35](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L35)

Represents an option list field of a [[PDFForm]].

[[PDFOptionList]] fields are interactive lists of options. The purpose of an
option list is to enable users to select one or more options from a set of
possible options. Users are able to see the full set of options without
first having to click on the field (though scrolling may be necessary).
Clicking an option in the list will cause it to be selected and displayed
with a highlighted background. Some option lists allow users to select
more than one option (see [[PDFOptionList.isMultiselect]]).

## Extends

- [`PDFField`](../wiki/@chr33s.pdf.Class.PDFField)

## Properties

### acroField

> `readonly` **acroField**: [`PDFAcroListBox`](../wiki/@chr33s.pdf.Class.PDFAcroListBox)

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:52](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L52)

The low-level PDFAcroListBox wrapped by this option list.

#### Overrides

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`acroField`](../wiki/@chr33s.pdf.Class.PDFField#acrofield)

***

### doc

> `readonly` **doc**: [`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:84](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L84)

The document to which this field belongs.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`doc`](../wiki/@chr33s.pdf.Class.PDFField#doc)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:81](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L81)

The unique reference assigned to this field within the document.

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`ref`](../wiki/@chr33s.pdf.Class.PDFField#ref)

## Methods

### addOptions()

> **addOptions**(`options`): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:150](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L150)

Add to the list of options that are available for this option list. Users
will be able to select these values in a PDF reader. In addition to the
values passed as `options`, any preexisting options for this option list
will still be available for users to select.
For example:
```js
const optionList = form.getOptionList('rockets.optionList')
optionList.addOptions(['Saturn IV', 'Falcon Heavy'])
```
This method will mark this option list as dirty. See
[[PDFOptionList.setOptions]] for more details about what this means.

#### Parameters

##### options

New options that should be available in this option list.

`string` | `string`[]

#### Returns

`void`

***

### addToPage()

> **addToPage**(`page`, `options?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:418](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L418)

Show this option list on the specified page. For example:
```js
const ubuntuFont = await pdfDoc.embedFont(ubuntuFontBytes)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const optionList = form.createOptionList('best.gundams')
optionList.setOptions(['Exia', 'Dynames', 'Kyrios', 'Virtue'])
optionList.select(['Exia', 'Virtue'])

optionList.addToPage(page, {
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
This will create a new widget for this option list field.

#### Parameters

##### page

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The page to which this option list widget should be added.

##### options?

`FieldAppearanceOptions`

The options to be used when adding this option list widget.

#### Returns

`Promise`\<`void`\>

***

### clear()

> **clear**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:224](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L224)

Clear all selected values for this option list. This operation is
equivalent to selecting an empty list. This method will update the
underlying state of the option list to indicate that no values have been
selected.
For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.clear()
```
This method will mark this option list as dirty. See
[[PDFOptionList.setOptions]] for more details about what this means.

#### Returns

`void`

***

### createImageAppearanceStream()

> `protected` **createImageAppearanceStream**(`widget`, `image`, `alignment`): [`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

Defined in: [packages/pdf/src/api/form/pdf-field.ts:417](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L417)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:261](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L261)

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

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:488](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L488)

Update the appearance streams for each of this option list's widgets using
the default appearance provider for option lists. For example:
```js
const helvetica = await pdfDoc.embedFont(StandardFonts.Helvetica)
const optionList = form.getOptionList('some.optionList.field')
optionList.defaultUpdateAppearances(helvetica)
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

### disableExporting()

> **disableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:235](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L235)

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

### disableMultiselect()

> **disableMultiselect**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:342](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L342)

Do not allow users to select more than one option from this option list.
For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.disableMultiselect()
```

#### Returns

`void`

***

### disableReadOnly()

> **disableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:158](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L158)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:196](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L196)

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

### disableSelectOnClick()

> **disableSelectOnClick**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:386](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L386)

Wait to store the option selected by a user until they leave this option
list field (by clicking outside of it - on another field, for example).
For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.disableSelectOnClick()
```

#### Returns

`void`

***

### disableSorting()

> **disableSorting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:304](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L304)

Do not always display the options of this option list in alphabetical
order. Instead, display the options in whichever order they were added
to this option list. For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.disableSorting()
```

#### Returns

`void`

***

### enableExporting()

> **enableExporting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:223](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L223)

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

### enableMultiselect()

> **enableMultiselect**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:330](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L330)

Allow users to select more than one option from this option list.
For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.enableMultiselect()
```

#### Returns

`void`

***

### enableReadOnly()

> **enableReadOnly**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:146](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L146)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:184](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L184)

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

### enableSelectOnClick()

> **enableSelectOnClick**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:373](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L373)

Store the option selected by a user immediately after the user clicks the
option. Do not wait for the user to leave this option list field (by
clicking outside of it - on another field, for example). For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.enableSelectOnClick()
```

#### Returns

`void`

***

### enableSorting()

> **enableSorting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:291](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L291)

Always display the options of this option list in alphabetical order,
irrespective of the order in which the options were added to this option
list.
For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.enableSorting()
```

#### Returns

`void`

***

### getName()

> **getName**(): `string`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:116](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L116)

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

### getOptions()

> **getOptions**(): `string`[]

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:73](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L73)

Get the list of available options for this option list. These options will
be displayed to users who view this option list in a PDF reader.
For example:
```js
const optionList = form.getOptionList('some.optionList.field')
const options = optionList.getOptions()
console.log('Option List options:', options)
```

#### Returns

`string`[]

The options for this option list.

***

### getSelected()

> **getSelected**(): `string`[]

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:90](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L90)

Get the selected options for this option list. These are the values that
were selected by a human user via a PDF reader, or programatically via
software.
For example:
```js
const optionList = form.getOptionList('some.optionList.field')
const selections = optionList.getSelected()
console.log('Option List selections:', selections)
```

#### Returns

`string`[]

The selected options for this option list.

***

### isDirty()

> `protected` **isDirty**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:257](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L257)

#### Returns

`boolean`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`isDirty`](../wiki/@chr33s.pdf.Class.PDFField#isdirty)

***

### isExported()

> **isExported**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:211](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L211)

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

### isMultiselect()

> **isMultiselect**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:318](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L318)

Returns `true` if multiple options can be selected from this option list.
See [[PDFOptionList.enableMultiselect]] and
[[PDFOptionList.disableMultiselect]]. For example:
```js
const optionList = form.getOptionList('some.optionList.field')
if (optionList.isMultiselect()) console.log('Multiselect is enabled')
```

#### Returns

`boolean`

Whether or not multiple options can be selected.

***

### isReadOnly()

> **isReadOnly**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:131](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L131)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:172](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L172)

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

### isSelectOnClick()

> **isSelectOnClick**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:360](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L360)

Returns `true` if the option selected by a user is stored, or "committed",
when the user clicks the option. The alternative is that the user's
selection is stored when the user leaves this option list field (by
clicking outside of it - on another field, for example). See
[[PDFOptionList.enableSelectOnClick]] and
[[PDFOptionList.disableSelectOnClick]]. For example:
```js
const optionList = form.getOptionList('some.optionList.field')
if (optionList.isSelectOnClick()) console.log('Select on click is enabled')
```

#### Returns

`boolean`

Whether or not options are selected immediately after they are
         clicked.

***

### isSorted()

> **isSorted**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:277](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L277)

Returns `true` if the options of this option list are always displayed
in alphabetical order, irrespective of the order in which the options
were added to the option list. See [[PDFOptionList.enableSorting]] and
[[PDFOptionList.disableSorting]]. For example:
```js
const optionList = form.getOptionList('some.optionList.field')
if (optionList.isSorted()) console.log('Sorting is enabled')
```

#### Returns

`boolean`

Whether or not this option list is sorted.

***

### markAsClean()

> `protected` **markAsClean**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:253](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L253)

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`markAsClean`](../wiki/@chr33s.pdf.Class.PDFField#markasclean)

***

### markAsDirty()

> `protected` **markAsDirty**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:249](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L249)

#### Returns

`void`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`markAsDirty`](../wiki/@chr33s.pdf.Class.PDFField#markasdirty)

***

### needsAppearancesUpdate()

> **needsAppearancesUpdate**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:465](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L465)

Returns `true` if this option list has been marked as dirty, or if any of
this option list's widgets do not have an appearance stream. For example:
```js
const optionList = form.getOptionList('some.optionList.field')
if (optionList.needsAppearancesUpdate()) console.log('Needs update')
```

#### Returns

`boolean`

Whether or not this option list needs an appearance update.

#### Overrides

`PDFField.needsAppearancesUpdate`

***

### select()

> **select**(`options`, `merge`): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:186](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L186)

Select one or more values for this option list. This operation is analogous
to a human user opening the option list in a PDF reader and clicking on one
or more values to select them. This method will update the underlying state
of the option list to indicate which values have been selected. PDF
libraries and readers will be able to extract these values from the saved
document and determine which values were selected.
For example:
```js
const optionList = form.getOptionList('best.superheroes.optionList')
optionList.select(['One Punch Man', 'Iron Man'])
```
This method will mark this option list as dirty. See
[[PDFOptionList.setOptions]] for more details about what this means.

#### Parameters

##### options

The options to be selected.

`string` | `string`[]

##### merge

`boolean` = `false`

Whether or not existing selections should be preserved.

#### Returns

`void`

***

### setFontSize()

> **setFontSize**(`fontSize`): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:260](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L260)

Set the font size for this field. Larger font sizes will result in larger
text being displayed when PDF readers render this option list. Font sizes
may be integer or floating point numbers. Supplying a negative font size
will cause this method to throw an error.

For example:
```js
const optionList = form.getOptionList('some.optionList.field')
optionList.setFontSize(4)
optionList.setFontSize(15.7)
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

### setOptions()

> **setOptions**(`options`): `void`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:126](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L126)

Set the list of options that are available for this option list. These are
the values that will be available for users to select when they view this
option list in a PDF reader. Note that preexisting options for this
option list will be removed. Only the values passed as `options` will be
available to select.

For example:
```js
const optionList = form.getOptionList('planets.optionList')
optionList.setOptions(['Earth', 'Mars', 'Pluto', 'Venus'])
```

This method will mark this option list as dirty, causing its appearance
streams to be updated when either [[PDFDocument.save]] or
[[PDFForm.updateFieldAppearances]] is called. The updated streams will
display the options this field contains inside the widgets of this text
field (with selected options highlighted).

**IMPORTANT:** The default font used to update appearance streams is
[[StandardFonts.Helvetica]]. Note that this is a WinAnsi font. This means
that encoding errors will be thrown if this field contains any options
with characters outside the WinAnsi character set (the latin alphabet).

Embedding a custom font and passing it to
[[PDFForm.updateFieldAppearances]] or [[PDFOptionList.updateAppearances]]
allows you to generate appearance streams with characters outside the
latin alphabet (assuming the custom font supports them).

#### Parameters

##### options

`string`[]

The options that should be available in this option list.

#### Returns

`void`

***

### updateAppearances()

> **updateAppearances**(`font`, `provider?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:509](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L509)

Update the appearance streams for each of this option list's widgets using
the given appearance provider. If no `provider` is passed, the default
appearance provider for option lists will be used. For example:
```js
const helvetica = await pdfDoc.embedFont(StandardFonts.Helvetica)
const optionList = form.getOptionList('some.optionList.field')
optionList.updateAppearances(helvetica, (field, widget, font) => {
  ...
  return drawOptionList(...)
})
```

#### Parameters

##### font

[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)

The font to be used for creating the appearance streams.

##### provider?

`OptionListAppearanceProvider`

Optionally, the appearance provider to be used for
                generating the contents of the appearance streams.

#### Returns

`Promise`\<`void`\>

***

### updateOnOffWidgetAppearance()

> `protected` **updateOnOffWidgetAppearance**(`widget`, `onValue`, `__namedParameters`): `void`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:336](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L336)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:348](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L348)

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

Defined in: [packages/pdf/src/api/form/pdf-field.ts:324](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-field.ts#L324)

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

> `static` **of**(`acroListBox`, `ref`, `doc`): `PDFOptionList`

Defined in: [packages/pdf/src/api/form/pdf-option-list.ts:48](https://github.com/chr33s/pdf/blob/d9d3a2051e05c70b6c5f0c41b8a90073af35c08d/packages/pdf/src/api/form/pdf-option-list.ts#L48)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFForm.getOptionList]] method, which will create
> an instance of [[PDFOptionList]] for you.

Create an instance of [[PDFOptionList]] from an existing acroListBox and
ref

#### Parameters

##### acroListBox

[`PDFAcroListBox`](../wiki/@chr33s.pdf.Class.PDFAcroListBox)

The underlying `PDFAcroListBox` for this option list.

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The unique reference for this option list.

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

The document to which this option list will belong.

#### Returns

`PDFOptionList`
