[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFAcroForm

# Class: PDFAcroForm

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L10)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:11](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L11)

## Methods

### addField()

> **addField**(`field`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:60](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L60)

#### Parameters

##### field

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### Fields()

> **Fields**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:24](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L24)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### getAllFields()

> **getAllFields**(): \[[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField), [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\][]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:40](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L40)

#### Returns

\[[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField), [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\][]

***

### getFields()

> **getFields**(): \[[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField), [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\][]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:30](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L30)

#### Returns

\[[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField), [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)\][]

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:81](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L81)

#### Returns

`object`

##### Fields

> **Fields**: [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray)

***

### removeField()

> **removeField**(`field`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:65](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L65)

#### Parameters

##### field

[`PDFAcroField`](../wiki/@chr33s.pdf..Class.PDFAcroField)

#### Returns

`void`

***

### create()

> `static` **create**(`context`): `PDFAcroForm`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:15](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L15)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFAcroForm`

***

### fromDict()

> `static` **fromDict**(`dict`): `PDFAcroForm`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:13](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/pdf-acro-form.ts#L13)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`PDFAcroForm`
