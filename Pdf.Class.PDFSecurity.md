[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFSecurity

# Class: PDFSecurity

Defined in: [packages/pdf/src/core/security/pdf-security.ts:93](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L93)

## Constructors

### Constructor

> **new PDFSecurity**(`context`, `options`): `PDFSecurity`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:106](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L106)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### options

[`SecurityOptions`](../wiki/Pdf.Interface.SecurityOptions)

#### Returns

`PDFSecurity`

## Properties

### context

> **context**: [`PDFContext`](../wiki/Pdf.Class.PDFContext)

Defined in: [packages/pdf/src/core/security/pdf-security.ts:94](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L94)

## Methods

### encrypt()

> **encrypt**(): `PDFSecurity`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:354](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L354)

#### Returns

`PDFSecurity`

***

### getEncryptFn()

> **getEncryptFn**(`obj`, `gen`): (`buffer`) => `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [packages/pdf/src/core/security/pdf-security.ts:296](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L296)

#### Parameters

##### obj

`number`

##### gen

`number`

#### Returns

> (`buffer`): `Uint8Array`\<`ArrayBufferLike`\>

##### Parameters

###### buffer

`Uint8Array`

##### Returns

`Uint8Array`\<`ArrayBufferLike`\>

***

### create()

> `static` **create**(`context`, `options`): `PDFSecurity`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:102](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L102)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### options

[`SecurityOptions`](../wiki/Pdf.Interface.SecurityOptions)

#### Returns

`PDFSecurity`
