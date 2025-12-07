[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFAcroChoice

# Class: PDFAcroChoice

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:9](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L9)

## Extends

- [`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal)

## Extended by

- [`PDFAcroComboBox`](../wiki/@chr33s.pdf..Class.PDFAcroComboBox)
- [`PDFAcroListBox`](../wiki/@chr33s.pdf..Class.PDFAcroListBox)

## Constructors

### Constructor

> `protected` **new PDFAcroChoice**(`dict`, `ref`): `PDFAcroChoice`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroChoice`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`constructor`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`dict`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`ref`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#ref)

## Methods

### addWidget()

> **addWidget**(`ref`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:29](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L29)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`addWidget`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#addwidget)

***

### ascend()

> **ascend**(`visitor`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:162](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L162)

#### Parameters

##### visitor

(`node`) => `any`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`ascend`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#ascend)

***

### clearFlag()

> **clearFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:144](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L144)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`clearFlag`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`DA`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`Ff`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#ff)

***

### FT()

> **FT**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:11](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L11)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`FT`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#ft)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`getDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#getdefaultappearance)

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`getFlags`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`getFullyQualifiedName`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#getfullyqualifiedname)

***

### getInheritableAttribute()

> **getInheritableAttribute**(`name`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:154](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L154)

#### Parameters

##### name

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`getInheritableAttribute`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#getinheritableattribute)

***

### getOptions()

> **getOptions**(): `object`[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:100](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L100)

#### Returns

`object`[]

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`getParent`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`getPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#getpartialname)

***

### getValues()

> **getValues**(): ([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:63](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L63)

#### Returns

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

***

### getWidgets()

> **getWidgets**(): [`PDFWidgetAnnotation`](../wiki/@chr33s.pdf..Class.PDFWidgetAnnotation)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:16](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L16)

#### Returns

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf..Class.PDFWidgetAnnotation)[]

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`getWidgets`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#getwidgets)

***

### hasFlag()

> **hasFlag**(`flag`): `boolean`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:134](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L134)

#### Parameters

##### flag

`number`

#### Returns

`boolean`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`hasFlag`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`Kids`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:50](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L50)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`normalizedEntries`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#normalizedentries)

***

### Opt()

> **Opt**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:84](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L84)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### removeWidget()

> **removeWidget**(`idx`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:34](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L34)

#### Parameters

##### idx

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`removeWidget`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#removewidget)

***

### setDefaultAppearance()

> **setDefaultAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:95](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L95)

#### Parameters

##### appearance

`string`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setdefaultappearance)

***

### setFlag()

> **setFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:139](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L139)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setFlag`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setflag)

***

### setFlags()

> **setFlags**(`flags`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:130](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L130)

#### Parameters

##### flags

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setFlags`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setflags)

***

### setFlagTo()

> **setFlagTo**(`flag`, `enable`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:149](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L149)

#### Parameters

##### flag

`number`

##### enable

`boolean`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setFlagTo`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setflagto)

***

### setFontSize()

> **setFontSize**(`fontSize`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:109](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L109)

#### Parameters

##### fontSize

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setFontSize`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setfontsize)

***

### setKids()

> **setKids**(`kids`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:57](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L57)

#### Parameters

##### kids

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setKids`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setkids)

***

### setOptions()

> **setOptions**(`options`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:88](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L88)

#### Parameters

##### options

`object`[]

#### Returns

`void`

***

### setParent()

> **setParent**(`parent`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:75](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L75)

#### Parameters

##### parent

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) | `undefined`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setParent`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setparent)

***

### setPartialName()

> **setPartialName**(`partialName`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:90](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L90)

#### Parameters

##### partialName

`string` | `undefined`

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`setPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#setpartialname)

***

### setValues()

> **setValues**(`values`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:10](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L10)

#### Parameters

##### values

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

#### Returns

`void`

***

### T()

> **T**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`T`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#t)

***

### updateSelectedIndices()

> **updateSelectedIndices**(`values`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:46](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L46)

#### Parameters

##### values

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

#### Returns

`void`

***

### V()

> **V**(): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`V`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#v)

***

### valuesAreValid()

> **valuesAreValid**(`values`): `boolean`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-choice.ts:35](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-choice.ts#L35)

#### Parameters

##### values

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[]

#### Returns

`boolean`

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): [`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:9](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L9)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal)

#### Inherited from

[`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal).[`fromDict`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal#fromdict)
