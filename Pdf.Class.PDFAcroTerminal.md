[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFAcroTerminal

# Class: PDFAcroTerminal

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L8)

## Extends

- [`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField)

## Extended by

- [`PDFAcroButton`](../wiki/Pdf.Class.PDFAcroButton)
- [`PDFAcroChoice`](../wiki/Pdf.Class.PDFAcroChoice)
- [`PDFAcroSignature`](../wiki/Pdf.Class.PDFAcroSignature)
- [`PDFAcroText`](../wiki/Pdf.Class.PDFAcroText)

## Constructors

### Constructor

> `protected` **new PDFAcroTerminal**(`dict`, `ref`): `PDFAcroTerminal`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroTerminal`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`constructor`](../wiki/Pdf.Class.PDFAcroField#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`dict`](../wiki/Pdf.Class.PDFAcroField#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/Pdf.Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`ref`](../wiki/Pdf.Class.PDFAcroField#ref)

## Methods

### addWidget()

> **addWidget**(`ref`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L29)

#### Parameters

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`ascend`](../wiki/Pdf.Class.PDFAcroField#ascend)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`clearFlag`](../wiki/Pdf.Class.PDFAcroField#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`DA`](../wiki/Pdf.Class.PDFAcroField#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`Ff`](../wiki/Pdf.Class.PDFAcroField#ff)

***

### FT()

> **FT**(): [`PDFName`](../wiki/Pdf.Class.PDFName)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L11)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`getDefaultAppearance`](../wiki/Pdf.Class.PDFAcroField#getdefaultappearance)

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`getFlags`](../wiki/Pdf.Class.PDFAcroField#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`getFullyQualifiedName`](../wiki/Pdf.Class.PDFAcroField#getfullyqualifiedname)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`getInheritableAttribute`](../wiki/Pdf.Class.PDFAcroField#getinheritableattribute)

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`getParent`](../wiki/Pdf.Class.PDFAcroField#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`getPartialName`](../wiki/Pdf.Class.PDFAcroField#getpartialname)

***

### getWidgets()

> **getWidgets**(): [`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L16)

#### Returns

[`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)[]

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`hasFlag`](../wiki/Pdf.Class.PDFAcroField#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`Kids`](../wiki/Pdf.Class.PDFAcroField#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:50](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L50)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/Pdf.Class.PDFArray)

***

### removeWidget()

> **removeWidget**(`idx`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:34](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L34)

#### Parameters

##### idx

`number`

#### Returns

`void`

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setDefaultAppearance`](../wiki/Pdf.Class.PDFAcroField#setdefaultappearance)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setFlag`](../wiki/Pdf.Class.PDFAcroField#setflag)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setFlags`](../wiki/Pdf.Class.PDFAcroField#setflags)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setFlagTo`](../wiki/Pdf.Class.PDFAcroField#setflagto)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setFontSize`](../wiki/Pdf.Class.PDFAcroField#setfontsize)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setKids`](../wiki/Pdf.Class.PDFAcroField#setkids)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setParent`](../wiki/Pdf.Class.PDFAcroField#setparent)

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

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`setPartialName`](../wiki/Pdf.Class.PDFAcroField#setpartialname)

***

### T()

> **T**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`T`](../wiki/Pdf.Class.PDFAcroField#t)

***

### V()

> **V**(): [`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/Pdf.Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField).[`V`](../wiki/Pdf.Class.PDFAcroField#v)

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): `PDFAcroTerminal`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-terminal.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-terminal.ts#L9)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

##### ref

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFAcroTerminal`
