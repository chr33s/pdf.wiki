[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFAcroRadioButton

# Class: PDFAcroRadioButton

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:9](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L9)

## Extends

- [`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton)

## Constructors

### Constructor

> `protected` **new PDFAcroRadioButton**(`dict`, `ref`): `PDFAcroRadioButton`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroRadioButton`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`constructor`](../wiki/@chr33s.pdf..Class.PDFAcroButton#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`dict`](../wiki/@chr33s.pdf..Class.PDFAcroButton#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`ref`](../wiki/@chr33s.pdf..Class.PDFAcroButton#ref)

## Methods

### addOpt()

> **addOpt**(`opt`, `useExistingOptIdx`): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:76](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-button.ts#L76)

Reuses existing opt if one exists with the same value (assuming
`useExistingIdx` is `true`). Returns index of existing (or new) opt.

#### Parameters

##### opt

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) | [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

##### useExistingOptIdx

`boolean`

#### Returns

`number`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`addOpt`](../wiki/@chr33s.pdf..Class.PDFAcroButton#addopt)

***

### addWidget()

> **addWidget**(`ref`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L29)

#### Parameters

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`addWidget`](../wiki/@chr33s.pdf..Class.PDFAcroButton#addwidget)

***

### addWidgetWithOpt()

> **addWidgetWithOpt**(`widget`, `opt`, `useExistingOptIdx`): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:96](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-button.ts#L96)

#### Parameters

##### widget

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

##### opt

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) | [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString)

##### useExistingOptIdx

`boolean`

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`addWidgetWithOpt`](../wiki/@chr33s.pdf..Class.PDFAcroButton#addwidgetwithopt)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`ascend`](../wiki/@chr33s.pdf..Class.PDFAcroButton#ascend)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`clearFlag`](../wiki/@chr33s.pdf..Class.PDFAcroButton#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`DA`](../wiki/@chr33s.pdf..Class.PDFAcroButton#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`Ff`](../wiki/@chr33s.pdf..Class.PDFAcroButton#ff)

***

### FT()

> **FT**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:11](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L11)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`FT`](../wiki/@chr33s.pdf..Class.PDFAcroButton#ft)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getdefaultappearance)

***

### getExportValues()

> **getExportValues**(): ([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[] \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:19](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-button.ts#L19)

#### Returns

([`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString))[] \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getExportValues`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getexportvalues)

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getFlags`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getFullyQualifiedName`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getfullyqualifiedname)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getInheritableAttribute`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getinheritableattribute)

***

### getOnValues()

> **getOnValues**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:44](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L44)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)[]

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getParent`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getpartialname)

***

### getValue()

> **getValue**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:38](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L38)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

***

### getWidgets()

> **getWidgets**(): [`PDFWidgetAnnotation`](../wiki/@chr33s.pdf..Class.PDFWidgetAnnotation)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:16](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L16)

#### Returns

[`PDFWidgetAnnotation`](../wiki/@chr33s.pdf..Class.PDFWidgetAnnotation)[]

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`getWidgets`](../wiki/@chr33s.pdf..Class.PDFAcroButton#getwidgets)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`hasFlag`](../wiki/@chr33s.pdf..Class.PDFAcroButton#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`Kids`](../wiki/@chr33s.pdf..Class.PDFAcroButton#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:50](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L50)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`normalizedEntries`](../wiki/@chr33s.pdf..Class.PDFAcroButton#normalizedentries)

***

### normalizeExportValues()

> **normalizeExportValues**(): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:56](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-button.ts#L56)

#### Returns

`void`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`normalizeExportValues`](../wiki/@chr33s.pdf..Class.PDFAcroButton#normalizeexportvalues)

***

### Opt()

> **Opt**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:11](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-button.ts#L11)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`Opt`](../wiki/@chr33s.pdf..Class.PDFAcroButton#opt)

***

### removeExportValue()

> **removeExportValue**(`idx`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:39](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-button.ts#L39)

#### Parameters

##### idx

`number`

#### Returns

`void`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`removeExportValue`](../wiki/@chr33s.pdf..Class.PDFAcroButton#removeexportvalue)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`removeWidget`](../wiki/@chr33s.pdf..Class.PDFAcroButton#removewidget)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setdefaultappearance)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setFlag`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setflag)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setFlags`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setflags)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setFlagTo`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setflagto)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setFontSize`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setfontsize)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setKids`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setkids)

***

### setOpt()

> **setOpt**(`opt`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-button.ts:15](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-button.ts#L15)

#### Parameters

##### opt

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

#### Returns

`void`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setOpt`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setopt)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setParent`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setparent)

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

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`setPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroButton#setpartialname)

***

### setValue()

> **setValue**(`value`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:22](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L22)

#### Parameters

##### value

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

`void`

***

### T()

> **T**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`T`](../wiki/@chr33s.pdf..Class.PDFAcroButton#t)

***

### V()

> **V**(): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`V`](../wiki/@chr33s.pdf..Class.PDFAcroButton#v)

***

### create()

> `static` **create**(`context`): `PDFAcroRadioButton`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:12](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L12)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFAcroRadioButton`

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): `PDFAcroRadioButton`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-radio-button.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-radio-button.ts#L10)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroRadioButton`

#### Overrides

[`PDFAcroButton`](../wiki/@chr33s.pdf..Class.PDFAcroButton).[`fromDict`](../wiki/@chr33s.pdf..Class.PDFAcroButton#fromdict)
