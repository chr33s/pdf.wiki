[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFRadioGroup

# Class: PDFRadioGroup

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:40](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L40)

Represents a radio group field of a [[PDFForm]].

[[PDFRadioGroup]] fields are collections of radio buttons. The purpose of a
radio group is to enable users to select one option from a set of mutually
exclusive choices. Each choice in a radio group is represented by a radio
button. Radio buttons each have two states: `on` and `off`. At most one
radio button in a group may be in the `on` state at any time. Users can
click on a radio button to select it (and thereby automatically deselect any
other radio button that might have already been selected). Some radio
groups allow users to toggle a selected radio button `off` by clicking on
it (see [[PDFRadioGroup.isOffToggleable]]).

Note that some radio groups allow multiple radio buttons to be in the `on`
state at the same type **if** they represent the same underlying value (see
[[PDFRadioGroup.isMutuallyExclusive]]).

## Extends

- [`PDFField`](../wiki/@chr33s.pdf.Class.PDFField)

## Properties

### acroField

> `readonly` **acroField**: [`PDFAcroRadioButton`](../wiki/@chr33s.pdf.Class.PDFAcroRadioButton)

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:58](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L58)

The low-level PDFAcroRadioButton wrapped by this radio group.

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

### addOptionToPage()

> **addOptionToPage**(`option`, `page`, `options?`): `Promise`\<`void`\>

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:332](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L332)

Add a new radio button to this group on the specified page. For example:
```js
const page = pdfDoc.addPage()

const form = pdfDoc.getForm()
const radioGroup = form.createRadioGroup('best.gundam')

const options = {
  x: 50,
  width: 25,
  height: 25,
  textColor: rgb(1, 0, 0),
  backgroundColor: rgb(0, 1, 0),
  borderColor: rgb(0, 0, 1),
  borderWidth: 2,
  rotate: degrees(90),
}

radioGroup.addOptionToPage('Exia', page, { ...options, y: 50 })
radioGroup.addOptionToPage('Dynames', page, { ...options, y: 110 })
```
This will create a new radio button widget for this radio group field.

#### Parameters

##### option

`string`

The option that the radio button widget represents.

##### page

[`PDFPage`](../wiki/@chr33s.pdf.Class.PDFPage)

The page to which the radio button widget should be added.

##### options?

`FieldAppearanceOptions`

The options to be used when adding the radio button widget.

#### Returns

`Promise`\<`void`\>

***

### clear()

> **clear**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:202](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L202)

Clear any selected option for this dropdown. This will result in all
radio buttons in this group being toggled off. This method will update
the underlying state of the dropdown to indicate that no radio buttons
have been selected.
For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
radioGroup.clear()
```
This method will mark this radio group as dirty. See
[[PDFRadioGroup.select]] for more details about what this means.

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

> **defaultUpdateAppearances**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:403](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L403)

Update the appearance streams for each of this group's radio button widgets
using the default appearance provider for radio groups. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
radioGroup.defaultUpdateAppearances()
```

#### Returns

`void`

#### Overrides

`PDFField.defaultUpdateAppearances`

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

### disableMutualExclusion()

> **disableMutualExclusion**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:301](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L301)

When the user clicks a radio button in this group only it will be selected.
No other radio buttons in the group will be selected, even if they share
the same underlying value. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
radioGroup.disableMutualExclusion()
```
Note that this option must be disabled prior to adding options to the
radio group. It does not currently apply retroactively to existing
radio buttons in the group.

#### Returns

`void`

***

### disableOffToggling()

> **disableOffToggling**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:250](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L250)

Prevent users from clicking on selected radio buttons in this group to
toggle them off. Clicking on a selected radio button will have no effect.
The only way to deselect a selected radio button is to click on a
different radio button in the group. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
radioGroup.disableOffToggling()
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

### enableMutualExclusion()

> **enableMutualExclusion**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:285](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L285)

When the user clicks a radio button in this group it will be selected. In
addition, any other radio buttons in this group that share the same
underlying value will also be selected. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
radioGroup.enableMutualExclusion()
```
Note that this option must be enabled prior to adding options to the
radio group. It does not currently apply retroactively to existing
radio buttons in the group.

#### Returns

`void`

***

### enableOffToggling()

> **enableOffToggling**(): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:236](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L236)

Allow users to click on selected radio buttons in this group to toggle
them off. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
radioGroup.enableOffToggling()
```
> **NOTE:** This feature is documented in the PDF specification
> (Table 226). However, most PDF readers do not respect this option and
> prevent users from toggling radio buttons off even when it is enabled.
> At the time of this writing (9/6/2020) Mac's Preview software did
> respect the option. Adobe Acrobat, Foxit Reader, and Google Chrome did
> not.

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

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:81](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L81)

Get the list of available options for this radio group. Each option is
represented by a radio button. These radio buttons are displayed at
various locations in the document, potentially on different pages (though
typically they are stacked horizontally or vertically on the same page).
For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
const options = radioGroup.getOptions()
console.log('Radio Group options:', options)
```

#### Returns

`string`[]

The options for this radio group.

***

### getSelected()

> **getSelected**(): `string` \| `undefined`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:104](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L104)

Get the selected option for this radio group. The selected option is
represented by the radio button in this group that is turned on. At most
one radio button in a group can be selected. If no buttons in this group
are selected, `undefined` is returned.
For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
const selected = radioGroup.getSelected()
console.log('Selected radio button:', selected)
```

#### Returns

`string` \| `undefined`

The selected option for this radio group.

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

### isMutuallyExclusive()

> **isMutuallyExclusive**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:269](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L269)

Returns `true` if the radio buttons in this group are mutually exclusive.
This means that when the user selects a radio button, only that specific
button will be turned on. Even if other radio buttons in the group
represent the same value, they will not be enabled. The alternative to
this is that clicking a radio button will select that button along with
any other radio buttons in the group that share the same value. See
[[PDFRadioGroup.enableMutualExclusion]] and
[[PDFRadioGroup.disableMutualExclusion]].
For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
if (radioGroup.isMutuallyExclusive()) console.log('Mutual exclusion is enabled')
```

#### Returns

`boolean`

***

### isOffToggleable()

> **isOffToggleable**(): `boolean`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:218](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L218)

Returns `true` if users can click on radio buttons in this group to toggle
them off. The alternative is that once a user clicks on a radio button
to select it, the only way to deselect it is by selecting on another radio
button in the group. See [[PDFRadioGroup.enableOffToggling]] and
[[PDFRadioGroup.disableOffToggling]]. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
if (radioGroup.isOffToggleable()) console.log('Off toggling is enabled')
```

#### Returns

`boolean`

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

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:381](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L381)

Returns `true` if any of this group's radio button widgets do not have an
appearance stream for their current state. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
if (radioGroup.needsAppearancesUpdate()) console.log('Needs update')
```

#### Returns

`boolean`

Whether or not this radio group needs an appearance update.

#### Overrides

`PDFField.needsAppearancesUpdate`

***

### select()

> **select**(`option`): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:165](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L165)

Select an option for this radio group. This operation is analogous to a
human user clicking one of the radio buttons in this group via a PDF
reader to toggle it on. This method will update the underlying state of
the radio group to indicate which option has been selected. PDF libraries
and readers will be able to extract this value from the saved document and
determine which option was selected.

For example:
```js
const radioGroup = form.getRadioGroup('best.superhero.radioGroup')
radioGroup.select('One Punch Man')
```

This method will mark this radio group as dirty, causing its appearance
streams to be updated when either [[PDFDocument.save]] or
[[PDFForm.updateFieldAppearances]] is called. The updated appearance
streams will display a dot inside the widget of this check box field
that represents the selected option.

#### Parameters

##### option

`string`

The option to be selected.

#### Returns

`void`

***

### updateAppearances()

> **updateAppearances**(`provider?`): `void`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:430](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L430)

Update the appearance streams for each of this group's radio button widgets
using the given appearance provider. If no `provider` is passed, the
default appearance provider for radio groups will be used. For example:
```js
const radioGroup = form.getRadioGroup('some.radioGroup.field')
radioGroup.updateAppearances((field, widget) => {
  ...
  return {
    normal: { on: drawRadioButton(...), off: drawRadioButton(...) },
    down: { on: drawRadioButton(...), off: drawRadioButton(...) },
  }
})
```

#### Parameters

##### provider?

`RadioGroupAppearanceProvider`

Optionally, the appearance provider to be used for
                generating the contents of the appearance streams.

#### Returns

`void`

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

> `static` **of**(`acroRadioButton`, `ref`, `doc`): `PDFRadioGroup`

Defined in: [packages/pdf/src/api/form/pdf-radio-group.ts:54](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/form/pdf-radio-group.ts#L54)

> **NOTE:** You probably don't want to call this method directly. Instead,
> consider using the [[PDFForm.getOptionList]] method, which will create an
> instance of [[PDFOptionList]] for you.

Create an instance of [[PDFOptionList]] from an existing acroRadioButton
and ref

#### Parameters

##### acroRadioButton

[`PDFAcroRadioButton`](../wiki/@chr33s.pdf.Class.PDFAcroRadioButton)

The underlying `PDFAcroRadioButton` for this
                       radio group.

##### ref

[`PDFRef`](../wiki/@chr33s.pdf.Class.PDFRef)

The unique reference for this radio group.

##### doc

[`PDFDocument`](../wiki/@chr33s.pdf.Class.PDFDocument)

The document to which this radio group will belong.

#### Returns

`PDFRadioGroup`
