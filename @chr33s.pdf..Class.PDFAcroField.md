[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFAcroField

# Class: PDFAcroField

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:20](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L20)

## Extended by

- [`PDFAcroNonTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroNonTerminal)
- [`PDFAcroTerminal`](../wiki/@chr33s.pdf..Class.PDFAcroTerminal)

## Constructors

### Constructor

> `protected` **new PDFAcroField**(`dict`, `ref`): `PDFAcroField`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroField`

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

## Methods

### ascend()

> **ascend**(`visitor`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:162](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L162)

#### Parameters

##### visitor

(`node`) => `any`

#### Returns

`void`

***

### clearFlag()

> **clearFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:144](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L144)

#### Parameters

##### flag

`number`

#### Returns

`void`

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

***

### getInheritableAttribute()

> **getInheritableAttribute**(`name`): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:154](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L154)

#### Parameters

##### name

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

***

### getParent()

> **getParent**(): `PDFAcroField` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

`PDFAcroField` \| `undefined`

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

***

### hasFlag()

> **hasFlag**(`flag`): `boolean`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:134](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L134)

#### Parameters

##### flag

`number`

#### Returns

`boolean`

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### setDefaultAppearance()

> **setDefaultAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:95](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L95)

#### Parameters

##### appearance

`string`

#### Returns

`void`

***

### setFlag()

> **setFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:139](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L139)

#### Parameters

##### flag

`number`

#### Returns

`void`

***

### setFlags()

> **setFlags**(`flags`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:130](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L130)

#### Parameters

##### flags

`number`

#### Returns

`void`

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

***

### setFontSize()

> **setFontSize**(`fontSize`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:109](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L109)

#### Parameters

##### fontSize

`number`

#### Returns

`void`

***

### setKids()

> **setKids**(`kids`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:57](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L57)

#### Parameters

##### kids

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)[]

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

***

### setPartialName()

> **setPartialName**(`partialName`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:90](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L90)

#### Parameters

##### partialName

`string` | `undefined`

#### Returns

`void`

***

### T()

> **T**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

***

### V()

> **V**(): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`
