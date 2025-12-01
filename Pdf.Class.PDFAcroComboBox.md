[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFAcroComboBox

# Class: PDFAcroComboBox

Defined in: [packages/pdf/src/core/acroform/pdf-acro-combo-box.ts:7](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-combo-box.ts#L7)

## Extends

- [`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice)

## Constructors

### Constructor

> `protected` **new PDFAcroComboBox**(`dict`, `ref`): `PDFAcroComboBox`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroComboBox`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`constructor`](../wiki/Pdf.Class.PDFAcroChoice#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`dict`](../wiki/Pdf.Class.PDFAcroChoice#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`ref`](../wiki/Pdf.Class.PDFAcroChoice#ref)

## Methods

### addWidget()

> **addWidget**(`ref`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L29)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`addWidget`](../wiki/Pdf.Class.PDFAcroChoice#addwidget)

***

### ascend()

> **ascend**(`visitor`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:162](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L162)

#### Parameters

##### visitor

(`node`) => `any`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`ascend`](../wiki/Pdf.Class.PDFAcroChoice#ascend)

***

### clearFlag()

> **clearFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:144](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L144)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`clearFlag`](../wiki/Pdf.Class.PDFAcroChoice#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`DA`](../wiki/Pdf.Class.PDFAcroChoice#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`Ff`](../wiki/Pdf.Class.PDFAcroChoice#ff)

***

### FT()

> **FT**(): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L11)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`FT`](../wiki/Pdf.Class.PDFAcroChoice#ft)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getDefaultAppearance`](../wiki/Pdf.Class.PDFAcroChoice#getdefaultappearance)

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getFlags`](../wiki/Pdf.Class.PDFAcroChoice#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getFullyQualifiedName`](../wiki/Pdf.Class.PDFAcroChoice#getfullyqualifiedname)

***

### getInheritableAttribute()

> **getInheritableAttribute**(`name`): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:154](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L154)

#### Parameters

##### name

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getInheritableAttribute`](../wiki/Pdf.Class.PDFAcroChoice#getinheritableattribute)

***

### getOptions()

> **getOptions**(): `object`[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:100](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L100)

#### Returns

`object`[]

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getOptions`](../wiki/Pdf.Class.PDFAcroChoice#getoptions)

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getParent`](../wiki/Pdf.Class.PDFAcroChoice#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getPartialName`](../wiki/Pdf.Class.PDFAcroChoice#getpartialname)

***

### getValues()

> **getValues**(): ([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:63](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L63)

#### Returns

([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[]

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getValues`](../wiki/Pdf.Class.PDFAcroChoice#getvalues)

***

### getWidgets()

> **getWidgets**(): [`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L16)

#### Returns

[`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`getWidgets`](../wiki/Pdf.Class.PDFAcroChoice#getwidgets)

***

### hasFlag()

> **hasFlag**(`flag`): `boolean`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:134](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L134)

#### Parameters

##### flag

`number`

#### Returns

`boolean`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`hasFlag`](../wiki/Pdf.Class.PDFAcroChoice#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`Kids`](../wiki/Pdf.Class.PDFAcroChoice#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:50](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L50)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/Pdf.Class.PDFArray)

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`normalizedEntries`](../wiki/Pdf.Class.PDFAcroChoice#normalizedentries)

***

### Opt()

> **Opt**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:84](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L84)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`Opt`](../wiki/Pdf.Class.PDFAcroChoice#opt)

***

### removeWidget()

> **removeWidget**(`idx`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:34](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L34)

#### Parameters

##### idx

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`removeWidget`](../wiki/Pdf.Class.PDFAcroChoice#removewidget)

***

### setDefaultAppearance()

> **setDefaultAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:95](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L95)

#### Parameters

##### appearance

`string`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setDefaultAppearance`](../wiki/Pdf.Class.PDFAcroChoice#setdefaultappearance)

***

### setFlag()

> **setFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:139](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L139)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setFlag`](../wiki/Pdf.Class.PDFAcroChoice#setflag)

***

### setFlags()

> **setFlags**(`flags`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:130](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L130)

#### Parameters

##### flags

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setFlags`](../wiki/Pdf.Class.PDFAcroChoice#setflags)

***

### setFlagTo()

> **setFlagTo**(`flag`, `enable`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:149](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L149)

#### Parameters

##### flag

`number`

##### enable

`boolean`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setFlagTo`](../wiki/Pdf.Class.PDFAcroChoice#setflagto)

***

### setFontSize()

> **setFontSize**(`fontSize`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:109](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L109)

#### Parameters

##### fontSize

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setFontSize`](../wiki/Pdf.Class.PDFAcroChoice#setfontsize)

***

### setKids()

> **setKids**(`kids`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:57](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L57)

#### Parameters

##### kids

[`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setKids`](../wiki/Pdf.Class.PDFAcroChoice#setkids)

***

### setOptions()

> **setOptions**(`options`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:88](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L88)

#### Parameters

##### options

`object`[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setOptions`](../wiki/Pdf.Class.PDFAcroChoice#setoptions)

***

### setParent()

> **setParent**(`parent`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:75](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L75)

#### Parameters

##### parent

[`PDFRef`](../wiki/Pdf.Class.PDFRef) | `undefined`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setParent`](../wiki/Pdf.Class.PDFAcroChoice#setparent)

***

### setPartialName()

> **setPartialName**(`partialName`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:90](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L90)

#### Parameters

##### partialName

`string` | `undefined`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setPartialName`](../wiki/Pdf.Class.PDFAcroChoice#setpartialname)

***

### setValues()

> **setValues**(`values`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L10)

#### Parameters

##### values

([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`setValues`](../wiki/Pdf.Class.PDFAcroChoice#setvalues)

***

### T()

> **T**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`T`](../wiki/Pdf.Class.PDFAcroChoice#t)

***

### updateSelectedIndices()

> **updateSelectedIndices**(`values`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:46](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L46)

#### Parameters

##### values

([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`updateSelectedIndices`](../wiki/Pdf.Class.PDFAcroChoice#updateselectedindices)

***

### V()

> **V**(): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`V`](../wiki/Pdf.Class.PDFAcroChoice#v)

***

### valuesAreValid()

> **valuesAreValid**(`values`): `boolean`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:35](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L35)

#### Parameters

##### values

([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[]

#### Returns

`boolean`

#### Inherited from

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`valuesAreValid`](../wiki/Pdf.Class.PDFAcroChoice#valuesarevalid)

***

### create()

> `static` **create**(`context`): `PDFAcroComboBox`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-combo-box.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-combo-box.ts#L10)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFAcroComboBox`

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): `PDFAcroComboBox`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-combo-box.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-combo-box.ts#L8)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroComboBox`

#### Overrides

[`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice).[`fromDict`](../wiki/Pdf.Class.PDFAcroChoice#fromdict)
