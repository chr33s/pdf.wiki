[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFAcroText

# Class: PDFAcroText

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L10)

## Extends

- [`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal)

## Constructors

### Constructor

> `protected` **new PDFAcroText**(`dict`, `ref`): `PDFAcroText`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroText`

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

### getMaxLength()

> **getMaxLength**(): `number` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L42)

#### Returns

`number` \| `undefined`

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

### getQuadding()

> **getQuadding**(): `number` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:50](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L50)

#### Returns

`number` \| `undefined`

***

### getValue()

> **getValue**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:69](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L69)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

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

### MaxLen()

> **MaxLen**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L22)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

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

### Q()

> **Q**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L28)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

***

### removeMaxLength()

> **removeMaxLength**(): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L38)

#### Returns

`void`

***

### removeValue()

> **removeValue**(): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L65)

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

### setMaxLength()

> **setMaxLength**(`maxLength`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:34](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L34)

#### Parameters

##### maxLength

`number`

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

### setQuadding()

> **setQuadding**(`quadding`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:46](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L46)

#### Parameters

##### quadding

`0` | `1` | `2`

#### Returns

`void`

***

### setValue()

> **setValue**(`value`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:54](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L54)

#### Parameters

##### value

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) | [`PDFString`](../wiki/Pdf.Class.PDFString)

#### Returns

`void`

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

### create()

> `static` **create**(`context`): `PDFAcroText`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L13)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFAcroText`

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): `PDFAcroText`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-text.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-text.ts#L11)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroText`

#### Overrides

[`PDFAcroTerminal`](../wiki/Pdf.Class.PDFAcroTerminal).[`fromDict`](../wiki/Pdf.Class.PDFAcroTerminal#fromdict)
