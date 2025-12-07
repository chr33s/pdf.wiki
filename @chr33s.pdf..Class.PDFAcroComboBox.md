[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFAcroComboBox

# Class: PDFAcroComboBox

Defined in: [packages/pdf/src/core/acroform/pdf-acro-combo-box.ts:7](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-combo-box.ts#L7)

## Extends

- [`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice)

## Constructors

### Constructor

> `protected` **new PDFAcroComboBox**(`dict`, `ref`): `PDFAcroComboBox`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroComboBox`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`constructor`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`dict`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`ref`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#ref)

## Methods

### addWidget()

> **addWidget**(`ref`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L29)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`addWidget`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#addwidget)

***

### ascend()

> **ascend**(`visitor`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:162](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L162)

#### Parameters

##### visitor

(`node`) => `any`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`ascend`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#ascend)

***

### clearFlag()

> **clearFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:144](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L144)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`clearFlag`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`DA`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`Ff`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#ff)

***

### FT()

> **FT**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:11](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L11)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`FT`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#ft)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getdefaultappearance)

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getFlags`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getFullyQualifiedName`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getfullyqualifiedname)

***

### getInheritableAttribute()

> **getInheritableAttribute**(`name`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:154](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L154)

#### Parameters

##### name

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getInheritableAttribute`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getinheritableattribute)

***

### getOptions()

> **getOptions**(): `object`[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:100](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L100)

#### Returns

`object`[]

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getOptions`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getoptions)

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getParent`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getpartialname)

***

### getValues()

> **getValues**(): ([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:63](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L63)

#### Returns

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getValues`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getvalues)

***

### getWidgets()

> **getWidgets**(): [`PDFWidgetAnnotation`](../wiki/@chr33s.pdf..Class.PDFWidgetAnnotation)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:16](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L16)

#### Returns

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf..Class.PDFWidgetAnnotation)[]

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`getWidgets`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#getwidgets)

***

### hasFlag()

> **hasFlag**(`flag`): `boolean`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:134](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L134)

#### Parameters

##### flag

`number`

#### Returns

`boolean`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`hasFlag`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`Kids`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:50](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L50)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`normalizedEntries`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#normalizedentries)

***

### Opt()

> **Opt**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:84](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L84)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`Opt`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#opt)

***

### removeWidget()

> **removeWidget**(`idx`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:34](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L34)

#### Parameters

##### idx

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`removeWidget`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#removewidget)

***

### setDefaultAppearance()

> **setDefaultAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:95](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L95)

#### Parameters

##### appearance

`string`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setdefaultappearance)

***

### setFlag()

> **setFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:139](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L139)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setFlag`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setflag)

***

### setFlags()

> **setFlags**(`flags`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:130](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L130)

#### Parameters

##### flags

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setFlags`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setflags)

***

### setFlagTo()

> **setFlagTo**(`flag`, `enable`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:149](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L149)

#### Parameters

##### flag

`number`

##### enable

`boolean`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setFlagTo`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setflagto)

***

### setFontSize()

> **setFontSize**(`fontSize`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:109](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L109)

#### Parameters

##### fontSize

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setFontSize`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setfontsize)

***

### setKids()

> **setKids**(`kids`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:57](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L57)

#### Parameters

##### kids

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setKids`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setkids)

***

### setOptions()

> **setOptions**(`options`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:88](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L88)

#### Parameters

##### options

`object`[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setOptions`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setoptions)

***

### setParent()

> **setParent**(`parent`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:75](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L75)

#### Parameters

##### parent

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) | `undefined`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setParent`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setparent)

***

### setPartialName()

> **setPartialName**(`partialName`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:90](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L90)

#### Parameters

##### partialName

`string` | `undefined`

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setpartialname)

***

### setValues()

> **setValues**(`values`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L10)

#### Parameters

##### values

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`setValues`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#setvalues)

***

### T()

> **T**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`T`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#t)

***

### updateSelectedIndices()

> **updateSelectedIndices**(`values`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:46](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L46)

#### Parameters

##### values

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

#### Returns

`void`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`updateSelectedIndices`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#updateselectedindices)

***

### V()

> **V**(): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`V`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#v)

***

### valuesAreValid()

> **valuesAreValid**(`values`): `boolean`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:35](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L35)

#### Parameters

##### values

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

#### Returns

`boolean`

#### Inherited from

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`valuesAreValid`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#valuesarevalid)

***

### create()

> `static` **create**(`context`): `PDFAcroComboBox`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-combo-box.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-combo-box.ts#L10)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFAcroComboBox`

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): `PDFAcroComboBox`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-combo-box.ts:8](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-combo-box.ts#L8)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroComboBox`

#### Overrides

[`PDFAcroChoice`](../wiki/@chr33s.pdf..Class.PDFAcroChoice).[`fromDict`](../wiki/@chr33s.pdf..Class.PDFAcroChoice#fromdict)
