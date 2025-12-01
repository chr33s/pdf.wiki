[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFAcroButton

# Class: PDFAcroButton

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L10)

## Extends

- [`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal)

## Extended by

- [`PDFAcroCheckBox`](../wiki/Pdf.Class.PDFAcroCheckBox)
- [`PDFAcroPushButton`](../wiki/Pdf.Class.PDFAcroPushButton)
- [`PDFAcroRadioButton`](../wiki/Pdf.Class.PDFAcroRadioButton)

## Constructors

### Constructor

> `protected` **new PDFAcroButton**(`dict`, `ref`): `PDFAcroButton`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroButton`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`constructor`](../wiki/Pdf.Class.PDFAcroTerminal#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`dict`](../wiki/Pdf.Class.PDFAcroTerminal#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`ref`](../wiki/Pdf.Class.PDFAcroTerminal#ref)

## Methods

### addOpt()

> **addOpt**(`opt`, `useExistingOptIdx`): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:76](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L76)

Reuses existing opt if one exists with the same value (assuming
`useExistingIdx` is `true`). Returns index of existing (or new) opt.

#### Parameters

##### opt

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) | [`PDFString`](../wiki/Pdf.Class.PDFString)

##### useExistingOptIdx

`boolean`

#### Returns

`number`

***

### addWidget()

> **addWidget**(`ref`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L29)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`addWidget`](../wiki/Pdf.Class.PDFAcroTerminal#addwidget)

***

### addWidgetWithOpt()

> **addWidgetWithOpt**(`widget`, `opt`, `useExistingOptIdx`): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:96](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L96)

#### Parameters

##### widget

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

##### opt

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) | [`PDFString`](../wiki/Pdf.Class.PDFString)

##### useExistingOptIdx

`boolean`

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`ascend`](../wiki/Pdf.Class.PDFAcroTerminal#ascend)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`clearFlag`](../wiki/Pdf.Class.PDFAcroTerminal#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`DA`](../wiki/Pdf.Class.PDFAcroTerminal#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`Ff`](../wiki/Pdf.Class.PDFAcroTerminal#ff)

***

### FT()

> **FT**(): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L11)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`FT`](../wiki/Pdf.Class.PDFAcroTerminal#ft)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`getDefaultAppearance`](../wiki/Pdf.Class.PDFAcroTerminal#getdefaultappearance)

***

### getExportValues()

> **getExportValues**(): ([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[] \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L19)

#### Returns

([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[] \| `undefined`

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`getFlags`](../wiki/Pdf.Class.PDFAcroTerminal#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`getFullyQualifiedName`](../wiki/Pdf.Class.PDFAcroTerminal#getfullyqualifiedname)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`getInheritableAttribute`](../wiki/Pdf.Class.PDFAcroTerminal#getinheritableattribute)

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`getParent`](../wiki/Pdf.Class.PDFAcroTerminal#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`getPartialName`](../wiki/Pdf.Class.PDFAcroTerminal#getpartialname)

***

### getWidgets()

> **getWidgets**(): [`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L16)

#### Returns

[`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`getWidgets`](../wiki/Pdf.Class.PDFAcroTerminal#getwidgets)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`hasFlag`](../wiki/Pdf.Class.PDFAcroTerminal#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`Kids`](../wiki/Pdf.Class.PDFAcroTerminal#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:50](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L50)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/Pdf.Class.PDFArray)

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`normalizedEntries`](../wiki/Pdf.Class.PDFAcroTerminal#normalizedentries)

***

### normalizeExportValues()

> **normalizeExportValues**(): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L56)

#### Returns

`void`

***

### Opt()

> **Opt**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L11)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### removeExportValue()

> **removeExportValue**(`idx`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:39](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L39)

#### Parameters

##### idx

`number`

#### Returns

`void`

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`removeWidget`](../wiki/Pdf.Class.PDFAcroTerminal#removewidget)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setDefaultAppearance`](../wiki/Pdf.Class.PDFAcroTerminal#setdefaultappearance)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setFlag`](../wiki/Pdf.Class.PDFAcroTerminal#setflag)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setFlags`](../wiki/Pdf.Class.PDFAcroTerminal#setflags)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setFlagTo`](../wiki/Pdf.Class.PDFAcroTerminal#setflagto)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setFontSize`](../wiki/Pdf.Class.PDFAcroTerminal#setfontsize)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setKids`](../wiki/Pdf.Class.PDFAcroTerminal#setkids)

***

### setOpt()

> **setOpt**(`opt`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L15)

#### Parameters

##### opt

[`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

#### Returns

`void`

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setParent`](../wiki/Pdf.Class.PDFAcroTerminal#setparent)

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

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`setPartialName`](../wiki/Pdf.Class.PDFAcroTerminal#setpartialname)

***

### T()

> **T**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`T`](../wiki/Pdf.Class.PDFAcroTerminal#t)

***

### V()

> **V**(): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`V`](../wiki/Pdf.Class.PDFAcroTerminal#v)

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): [`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L9)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal)

#### Inherited from

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`fromDict`](../wiki/Pdf.Class.PDFAcroTerminal#fromdict)
