[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFAcroForm

# Class: PDFAcroForm

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L10)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L11)

## Methods

### addField()

> **addField**(`field`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:60](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L60)

#### Parameters

##### field

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`void`

***

### Fields()

> **Fields**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L24)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### getAllFields()

> **getAllFields**(): \[[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField), [`PDFRef`](../wiki/Pdf.Class.PDFRef)\][]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:40](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L40)

#### Returns

\[[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField), [`PDFRef`](../wiki/Pdf.Class.PDFRef)\][]

***

### getFields()

> **getFields**(): \[[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField), [`PDFRef`](../wiki/Pdf.Class.PDFRef)\][]

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:30](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L30)

#### Returns

\[[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField), [`PDFRef`](../wiki/Pdf.Class.PDFRef)\][]

***

### normalizedEntries()

> **normalizedEntries**(): `object`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:81](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L81)

#### Returns

`object`

##### Fields

> **Fields**: [`PDFArray`](../wiki/Pdf.Class.PDFArray)

***

### removeField()

> **removeField**(`field`): `void`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L65)

#### Parameters

##### field

[`PDFAcroField`](../wiki/Pdf.Class.PDFAcroField)

#### Returns

`void`

***

### create()

> `static` **create**(`context`): `PDFAcroForm`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L15)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFAcroForm`

***

### fromDict()

> `static` **fromDict**(`dict`): `PDFAcroForm`

Defined in: [packages/pdf/src/core/acroform/pdf-acro-form.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/acroform/pdf-acro-form.ts#L13)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`PDFAcroForm`
