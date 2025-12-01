[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / PDFSecurity

# Class: PDFSecurity

Defined in: [packages/pdf/src/core/security/pdf-security.ts:93](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/pdf/src/core/security/pdf-security.ts#L93)

## Constructors

### Constructor

> **new PDFSecurity**(`context`, `options`): `PDFSecurity`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:106](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/pdf/src/core/security/pdf-security.ts#L106)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

##### options

[`SecurityOptions`](../wiki/@chr33s.pdf.Interface.SecurityOptions)

#### Returns

`PDFSecurity`

## Properties

### context

> **context**: [`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

Defined in: [packages/pdf/src/core/security/pdf-security.ts:94](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/pdf/src/core/security/pdf-security.ts#L94)

## Methods

### encrypt()

> **encrypt**(): `PDFSecurity`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:354](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/pdf/src/core/security/pdf-security.ts#L354)

#### Returns

`PDFSecurity`

***

### getEncryptFn()

> **getEncryptFn**(`obj`, `gen`): (`buffer`) => `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [packages/pdf/src/core/security/pdf-security.ts:296](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/pdf/src/core/security/pdf-security.ts#L296)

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

Defined in: [packages/pdf/src/core/security/pdf-security.ts:102](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/pdf/src/core/security/pdf-security.ts#L102)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf.Class.PDFContext)

##### options

[`SecurityOptions`](../wiki/@chr33s.pdf.Interface.SecurityOptions)

#### Returns

`PDFSecurity`
