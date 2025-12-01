[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFAcroRadioButton

# Class: PDFAcroRadioButton

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L9)

## Extends

- [`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton)

## Constructors

### Constructor

> `protected` **new PDFAcroRadioButton**(`dict`, `ref`): `PDFAcroRadioButton`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroRadioButton`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`constructor`](../wiki/Pdf.Class.PDFAcroButton#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`dict`](../wiki/Pdf.Class.PDFAcroButton#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`ref`](../wiki/Pdf.Class.PDFAcroButton#ref)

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

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`addOpt`](../wiki/Pdf.Class.PDFAcroButton#addopt)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`addWidget`](../wiki/Pdf.Class.PDFAcroButton#addwidget)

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

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`addWidgetWithOpt`](../wiki/Pdf.Class.PDFAcroButton#addwidgetwithopt)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`ascend`](../wiki/Pdf.Class.PDFAcroButton#ascend)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`clearFlag`](../wiki/Pdf.Class.PDFAcroButton#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`DA`](../wiki/Pdf.Class.PDFAcroButton#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`Ff`](../wiki/Pdf.Class.PDFAcroButton#ff)

***

### FT()

> **FT**(): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L11)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`FT`](../wiki/Pdf.Class.PDFAcroButton#ft)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getDefaultAppearance`](../wiki/Pdf.Class.PDFAcroButton#getdefaultappearance)

***

### getExportValues()

> **getExportValues**(): ([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[] \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L19)

#### Returns

([`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString))[] \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getExportValues`](../wiki/Pdf.Class.PDFAcroButton#getexportvalues)

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getFlags`](../wiki/Pdf.Class.PDFAcroButton#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getFullyQualifiedName`](../wiki/Pdf.Class.PDFAcroButton#getfullyqualifiedname)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getInheritableAttribute`](../wiki/Pdf.Class.PDFAcroButton#getinheritableattribute)

***

### getOnValues()

> **getOnValues**(): [`PDFName`](../wiki/Pdf.Class.PDFName)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:44](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L44)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)[]

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getParent`](../wiki/Pdf.Class.PDFAcroButton#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getPartialName`](../wiki/Pdf.Class.PDFAcroButton#getpartialname)

***

### getValue()

> **getValue**(): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L38)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### getWidgets()

> **getWidgets**(): [`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L16)

#### Returns

[`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`getWidgets`](../wiki/Pdf.Class.PDFAcroButton#getwidgets)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`hasFlag`](../wiki/Pdf.Class.PDFAcroButton#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`Kids`](../wiki/Pdf.Class.PDFAcroButton#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:50](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L50)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/Pdf.Class.PDFArray)

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`normalizedEntries`](../wiki/Pdf.Class.PDFAcroButton#normalizedentries)

***

### normalizeExportValues()

> **normalizeExportValues**(): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L56)

#### Returns

`void`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`normalizeExportValues`](../wiki/Pdf.Class.PDFAcroButton#normalizeexportvalues)

***

### Opt()

> **Opt**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L11)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`Opt`](../wiki/Pdf.Class.PDFAcroButton#opt)

***

### removeExportValue()

> **removeExportValue**(`idx`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:39](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L39)

#### Parameters

##### idx

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`removeExportValue`](../wiki/Pdf.Class.PDFAcroButton#removeexportvalue)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`removeWidget`](../wiki/Pdf.Class.PDFAcroButton#removewidget)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setDefaultAppearance`](../wiki/Pdf.Class.PDFAcroButton#setdefaultappearance)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setFlag`](../wiki/Pdf.Class.PDFAcroButton#setflag)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setFlags`](../wiki/Pdf.Class.PDFAcroButton#setflags)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setFlagTo`](../wiki/Pdf.Class.PDFAcroButton#setflagto)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setFontSize`](../wiki/Pdf.Class.PDFAcroButton#setfontsize)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setKids`](../wiki/Pdf.Class.PDFAcroButton#setkids)

***

### setOpt()

> **setOpt**(`opt`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-button.ts#L15)

#### Parameters

##### opt

[`PDFObject`](../wiki/Pdf.Class.PDFObject)[]

#### Returns

`void`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setOpt`](../wiki/Pdf.Class.PDFAcroButton#setopt)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setParent`](../wiki/Pdf.Class.PDFAcroButton#setparent)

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

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`setPartialName`](../wiki/Pdf.Class.PDFAcroButton#setpartialname)

***

### setValue()

> **setValue**(`value`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L22)

#### Parameters

##### value

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Returns

`void`

***

### T()

> **T**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`T`](../wiki/Pdf.Class.PDFAcroButton#t)

***

### V()

> **V**(): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`V`](../wiki/Pdf.Class.PDFAcroButton#v)

***

### create()

> `static` **create**(`context`): `PDFAcroRadioButton`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L12)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFAcroRadioButton`

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): `PDFAcroRadioButton`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L10)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroRadioButton`

#### Overrides

[`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton).[`fromDict`](../wiki/Pdf.Class.PDFAcroButton#fromdict)
