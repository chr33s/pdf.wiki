[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFAcroNonTerminal

# Class: PDFAcroNonTerminal

Defined in: [packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts:7](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts#L7)

## Extends

- [`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField)

## Constructors

### Constructor

> `protected` **new PDFAcroNonTerminal**(`dict`, `ref`): `PDFAcroNonTerminal`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:24](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L24)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroNonTerminal`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`constructor`](../wiki/@chr33s.pdf..Class.PDFAcroField#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:21](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L21)

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`dict`](../wiki/@chr33s.pdf..Class.PDFAcroField#dict)

***

### ref

> `readonly` **ref**: [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:22](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L22)

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`ref`](../wiki/@chr33s.pdf..Class.PDFAcroField#ref)

## Methods

### addField()

> **addField**(`field`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts:16](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts#L16)

#### Parameters

##### field

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`ascend`](../wiki/@chr33s.pdf..Class.PDFAcroField#ascend)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`clearFlag`](../wiki/@chr33s.pdf..Class.PDFAcroField#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:51](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L51)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`DA`](../wiki/@chr33s.pdf..Class.PDFAcroField#da)

***

### Ff()

> **Ff**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:33](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L33)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`Ff`](../wiki/@chr33s.pdf..Class.PDFAcroField#ff)

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:99](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L99)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`getDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroField#getdefaultappearance)

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:126](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L126)

#### Returns

`number`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`getFlags`](../wiki/@chr33s.pdf..Class.PDFAcroField#getflags)

***

### getFullyQualifiedName()

> **getFullyQualifiedName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:80](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L80)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`getFullyQualifiedName`](../wiki/@chr33s.pdf..Class.PDFAcroField#getfullyqualifiedname)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`getInheritableAttribute`](../wiki/@chr33s.pdf..Class.PDFAcroField#getinheritableattribute)

***

### getParent()

> **getParent**(): [`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:61](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L61)

#### Returns

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`getParent`](../wiki/@chr33s.pdf..Class.PDFAcroField#getparent)

***

### getPartialName()

> **getPartialName**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:86](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L86)

#### Returns

`string` \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`getPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroField#getpartialname)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`hasFlag`](../wiki/@chr33s.pdf..Class.PDFAcroField#hasflag)

***

### Kids()

> **Kids**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:43](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L43)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`Kids`](../wiki/@chr33s.pdf..Class.PDFAcroField#kids)

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts:21](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts#L21)

#### Returns

`object`

##### Kids

> **Kids**: [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setDefaultAppearance`](../wiki/@chr33s.pdf..Class.PDFAcroField#setdefaultappearance)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setFlag`](../wiki/@chr33s.pdf..Class.PDFAcroField#setflag)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setFlags`](../wiki/@chr33s.pdf..Class.PDFAcroField#setflags)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setFlagTo`](../wiki/@chr33s.pdf..Class.PDFAcroField#setflagto)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setFontSize`](../wiki/@chr33s.pdf..Class.PDFAcroField#setfontsize)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setKids`](../wiki/@chr33s.pdf..Class.PDFAcroField#setkids)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setParent`](../wiki/@chr33s.pdf..Class.PDFAcroField#setparent)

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

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`setPartialName`](../wiki/@chr33s.pdf..Class.PDFAcroField#setpartialname)

***

### T()

> **T**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:29](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L29)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`T`](../wiki/@chr33s.pdf..Class.PDFAcroField#t)

***

### V()

> **V**(): [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-field.ts:38](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-field.ts#L38)

#### Returns

[`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject) \| `undefined`

#### Inherited from

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField).[`V`](../wiki/@chr33s.pdf..Class.PDFAcroField#v)

***

### create()

> `static` **create**(`context`): `PDFAcroNonTerminal`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts#L10)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFAcroNonTerminal`

***

### fromDict()

> `static` **fromDict**(`dict`, `ref`): `PDFAcroNonTerminal`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts:8](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-non-terminal.ts#L8)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

##### ref

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFAcroNonTerminal`
