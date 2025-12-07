[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFDropdown

# Class: PDFDropdown

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:36](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L36)

Represents a dropdown field of a [[PDFForm]].

[[PDFDropdown]] fields are interactive text boxes that display a single
element (the currently selected value). The purpose of a dropdown is to
enable users to select a single option from a set of possible options. Users
can click on a dropdown to view the full list of options it provides.
Clicking on an option in the list will cause it to be selected and displayed
in the dropdown's text box. Some dropdowns allow users to enter text
directly into the box from their keyboard, rather than only being allowed to
choose an option from the list (see [[PDFDropdown.isEditable]]).

## Extends

- [`PDFField`](../wiki/@chr33s.pdf.Class.PDFField)

## Properties

### acroField

> `readonly` **acroField**: [`PDFAcroComboBox`](../wiki/@chr33s.pdf.Class.PDFAcroComboBox)

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:52](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L52)

The low-level PDFAcroComboBox wrapped by this dropdown.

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

### addOptions()

> **addOptions**(`options`): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:133](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L133)

Add to the list of options that are available for this dropdown. Users
will be able to select these values in a PDF reader. In addition to the
values passed as `options`, any preexisting options for this dropdown will
still be available for users to select.
For example:
```js
const dropdown = form.getDropdown('rockets.dropdown')
dropdown.addOptions(['Saturn IV', 'Falcon Heavy'])
```

#### Parameters

##### options

New options that should be available in this dropdown.

`string` | `string`[]

#### Returns

`void`

***

### addToPage()

> **addToPage**(`page`, `options?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:499](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L499)

Show this dropdown on the specified page. For example:
```js
const ubuntuFont = await pdfDoc.embedFont(ubuntuFontBytes)
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const dropdown = form.createDropdown('best.gundam')
dropdown.setOptions(['Exia', 'Dynames'])
dropdown.select('Exia')

dropdown.addToPage(page, {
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
This will create a new widget for this dropdown field.

#### Parameters

##### page

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The page to which this dropdown widget should be added.

##### options?

`FieldAppearanceOptions`

The options to be used when adding this dropdown widget.

#### Returns

`Promise`\<`void`\>

***

### clear()

> **clear**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:231](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L231)

Clear all selected values for this dropdown. This operation is equivalent
to selecting an empty list. This method will update the underlying state
of the dropdown to indicate that no values have been selected.
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.clear()
```
This method will mark this text field as dirty. See [[PDFDropdown.select]]
for more details about what this means.

#### Returns

`void`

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

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:569](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L569)

Update the appearance streams for each of this dropdown's widgets using
the default appearance provider for dropdowns. For example:
```js
const helvetica = await pdfDoc.embedFont(StandardFonts.Helvetica)
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.defaultUpdateAppearances(helvetica)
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

### disableEditing()

> **disableEditing**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:304](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L304)

Do not allow users to edit the selected value of this dropdown in PDF
readers with their keyboard. This will constrain the selected value of
this dropdown to the list of available options. Users will only be able
to select an option from that list.
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.disableEditing()
```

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

### disableMultiselect()

> **disableMultiselect**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:383](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L383)

Do not allow users to select more than one option from this dropdown's
option list. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.disableMultiselect()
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

### disableSelectOnClick()

> **disableSelectOnClick**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:467](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L467)

Wait to store the option selected by a user until they leave this dropdown
field (by clicking outside of it - on another field, for example).
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.disableSelectOnClick()
```

#### Returns

`void`

***

### disableSorting()

> **disableSorting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:345](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L345)

Do not always display the option list of this dropdown in alphabetical
order. Instead, display the options in whichever order they were added
to the list. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.disableSorting()
```

#### Returns

`void`

***

### disableSpellChecking()

> **disableSpellChecking**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:423](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L423)

Do not allow PDF readers to spell check the selected option of this
dropdown. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.disableSpellChecking()
```

#### Returns

`void`

***

### enableEditing()

> **enableEditing**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:289](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L289)

Allow users to edit the selected value of this dropdown in PDF readers
with their keyboard. This means that the selected value of this dropdown
will not be constrained by the list of available options. However, if this
dropdown has any available options, users will still be allowed to select
from that list.
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.enableEditing()
```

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

### enableMultiselect()

> **enableMultiselect**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:371](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L371)

Allow users to select more than one option from this dropdown's option
list. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.enableMultiselect()
```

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

### enableSelectOnClick()

> **enableSelectOnClick**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:454](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L454)

Store the option selected by a user immediately after the user clicks the
option. Do not wait for the user to leave this dropdown field (by clicking
outside of it - on another field, for example). For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.enableSelectOnClick()
```

#### Returns

`void`

***

### enableSorting()

> **enableSorting**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:332](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L332)

Always display the option list of this dropdown in alphabetical order,
irrespective of the order in which the options were added to this dropdown.
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.enableSorting()
```

#### Returns

`void`

***

### enableSpellChecking()

> **enableSpellChecking**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:411](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L411)

Allow PDF readers to spell check the selected option of this dropdown.
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.enableSpellChecking()
```

#### Returns

`void`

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

### getOptions()

> **getOptions**(): `string`[]

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:73](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L73)

Get the list of available options for this dropdown. These options will be
displayed to users who click on this dropdown in a PDF reader.
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
const options = dropdown.getOptions()
console.log('Dropdown options:', options)
```

#### Returns

`string`[]

The options for this dropdown.

***

### getSelected()

> **getSelected**(): `string`[]

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:95](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L95)

Get the selected options for this dropdown. These are the values that were
selected by a human user via a PDF reader, or programatically via
software.
For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
const selections = dropdown.getSelected()
console.log('Dropdown selections:', selections)
```
> **NOTE:** Note that PDF readers only display one selected option when
> rendering dropdowns. However, the PDF specification does allow for
> multiple values to be selected in a dropdown. As such, the `pdf`
> API supports this. However, in most cases the array returned by this
> method will contain only a single element (or no elements).

#### Returns

`string`[]

The selected options in this dropdown.

***

### isDirty()

> `protected` **isDirty**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-field.ts:257](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-field.ts#L257)

#### Returns

`boolean`

#### Inherited from

[`PDFField`](../wiki/@chr33s.pdf.Class.PDFField).[`isDirty`](../wiki/@chr33s.pdf.Class.PDFField#isdirty)

***

### isEditable()

> **isEditable**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:273](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L273)

Returns `true` if users are allowed to edit the selected value of this
dropdown directly and are not constrained by the list of available
options. See [[PDFDropdown.enableEditing]] and
[[PDFDropdown.disableEditing]]. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
if (dropdown.isEditable()) console.log('Editing is enabled')
```

#### Returns

`boolean`

Whether or not this dropdown is editable.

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

### isMultiselect()

> **isMultiselect**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:359](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L359)

Returns `true` if multiple options can be selected from this dropdown's
option list. See [[PDFDropdown.enableMultiselect]] and
[[PDFDropdown.disableMultiselect]]. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
if (dropdown.isMultiselect()) console.log('Multiselect is enabled')
```

#### Returns

`boolean`

Whether or not multiple options can be selected.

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

### isSelectOnClick()

> **isSelectOnClick**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:441](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L441)

Returns `true` if the option selected by a user is stored, or "committed",
when the user clicks the option. The alternative is that the user's
selection is stored when the user leaves this dropdown field (by clicking
outside of it - on another field, for example). See
[[PDFDropdown.enableSelectOnClick]] and
[[PDFDropdown.disableSelectOnClick]]. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
if (dropdown.isSelectOnClick()) console.log('Select on click is enabled')
```

#### Returns

`boolean`

Whether or not options are selected immediately after they are
         clicked.

***

### isSorted()

> **isSorted**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:319](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L319)

Returns `true` if the option list of this dropdown is always displayed
in alphabetical order, irrespective of the order in which the options
were added to the dropdown. See [[PDFDropdown.enableSorting]] and
[[PDFDropdown.disableSorting]]. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
if (dropdown.isSorted()) console.log('Sorting is enabled')
```

#### Returns

`boolean`

Whether or not this dropdown's options are sorted.

***

### isSpellChecked()

> **isSpellChecked**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:399](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L399)

Returns `true` if the selected option should be spell checked by PDF
readers. Spell checking will only be performed if this dropdown allows
editing (see [[PDFDropdown.isEditable]]). See
[[PDFDropdown.enableSpellChecking]] and
[[PDFDropdown.disableSpellChecking]]. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
if (dropdown.isSpellChecked()) console.log('Spell checking is enabled')
```

#### Returns

`boolean`

Whether or not this dropdown can be spell checked.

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

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:546](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L546)

Returns `true` if this dropdown has been marked as dirty, or if any of
this dropdown's widgets do not have an appearance stream. For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
if (dropdown.needsAppearancesUpdate()) console.log('Needs update')
```

#### Returns

`boolean`

Whether or not this dropdown needs an appearance update.

#### Overrides

`PDFField.needsAppearancesUpdate`

***

### select()

> **select**(`options`, `merge`): `void`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:193](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L193)

Select one or more values for this dropdown. This operation is analogous
to a human user opening the dropdown in a PDF reader and clicking on a
value to select it. This method will update the underlying state of the
dropdown to indicate which values have been selected. PDF libraries and
readers will be able to extract these values from the saved document and
determine which values were selected.

For example:
```js
const dropdown = form.getDropdown('best.superhero.dropdown')
dropdown.select('One Punch Man')
```

This method will mark this dropdown as dirty, causing its appearance
streams to be updated when either [[PDFDocument.save]] or
[[PDFForm.updateFieldAppearances]] is called. The updated streams will
display the selected option inside the widgets of this dropdown.

**IMPORTANT:** The default font used to update appearance streams is
[[StandardFonts.Helvetica]]. Note that this is a WinAnsi font. This means
that encoding errors will be thrown if the selected option for this field
contains characters outside the WinAnsi character set (the latin alphabet).

Embedding a custom font and passing it to
[[PDFForm.updateFieldAppearances]] or [[PDFDropdown.updateAppearances]]
allows you to generate appearance streams with characters outside the
latin alphabet (assuming the custom font supports them).

Selecting an option that does not exist in this dropdown's option list
(see [[PDFDropdown.getOptions]]) will enable editing on this dropdown
(see [[PDFDropdown.enableEditing]]).

> **NOTE:** PDF readers only display one selected option when rendering
> dropdowns. However, the PDF specification does allow for multiple values
> to be selected in a dropdown. As such, the `pdf` API supports this.
> However, it is not recommended to select more than one value with this
> method, as only one will be visible. [[PDFOptionList]] fields are better
> suited for displaying multiple selected values.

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

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:256](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L256)

Set the font size for this field. Larger font sizes will result in larger
text being displayed when PDF readers render this dropdown. Font sizes may
be integer or floating point numbers. Supplying a negative font size will
cause this method to throw an error.

For example:
```js
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.setFontSize(4)
dropdown.setFontSize(15.7)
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

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:113](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L113)

Set the list of options that are available for this dropdown. These are
the values that will be available for users to select when they view this
dropdown in a PDF reader. Note that preexisting options for this dropdown
will be removed. Only the values passed as `options` will be available to
select.
For example:
```js
const dropdown = form.getDropdown('planets.dropdown')
dropdown.setOptions(['Earth', 'Mars', 'Pluto', 'Venus'])
```

#### Parameters

##### options

`string`[]

The options that should be available in this dropdown.

#### Returns

`void`

***

### updateAppearances()

> **updateAppearances**(`font`, `provider?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:590](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L590)

Update the appearance streams for each of this dropdown's widgets using
the given appearance provider. If no `provider` is passed, the default
appearance provider for dropdowns will be used. For example:
```js
const helvetica = await pdfDoc.embedFont(StandardFonts.Helvetica)
const dropdown = form.getDropdown('some.dropdown.field')
dropdown.updateAppearances(helvetica, (field, widget, font) => {
  ...
  return drawTextField(...)
})
```

#### Parameters

##### font

[`PDFFont`](../wiki/@chr33s.pdf.Class.PDFFont)

The font to be used for creating the appearance streams.

##### provider?

`DropdownAppearanceProvider`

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

> `static` **of**(`acroComboBox`, `ref`, `doc`): `PDFDropdown`

Defined in: [packages/pdf/src/api/form/pdf-dropdown.ts:48](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-dropdown.ts#L48)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFForm.getDropdown]] method, which will create an
> instance of [[PDFDropdown]] for you.

Create an instance of [[PDFDropdown]] from an existing acroComboBox and ref

#### Parameters

##### acroComboBox

[`PDFAcroComboBox`](../wiki/@chr33s.pdf.Class.PDFAcroComboBox)

The underlying `PDFAcroComboBox` for this dropdown.

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The unique reference for this dropdown.

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

The document to which this dropdown will belong.

#### Returns

`PDFDropdown`
