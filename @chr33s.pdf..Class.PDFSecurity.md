[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFSecurity

# Class: PDFSecurity

Defined in: [packages/pdf/src/core/security/pdf-security.ts:91](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/security/pdf-security.ts#L91)

## Constructors

### Constructor

> **new PDFSecurity**(`context`, `options`): `PDFSecurity`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:104](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/security/pdf-security.ts#L104)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### options

[`SecurityOptions`](../wiki/@chr33s.pdf..Interface.SecurityOptions)

#### Returns

`PDFSecurity`

## Properties

### context

> **context**: [`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

Defined in: [packages/pdf/src/core/security/pdf-security.ts:92](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/security/pdf-security.ts#L92)

## Methods

### encrypt()

> **encrypt**(): `PDFSecurity`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:347](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/security/pdf-security.ts#L347)

#### Returns

`PDFSecurity`

***

### getEncryptFn()

> **getEncryptFn**(`obj`, `gen`): (`buffer`) => `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [packages/pdf/src/core/security/pdf-security.ts:294](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/security/pdf-security.ts#L294)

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

Defined in: [packages/pdf/src/core/security/pdf-security.ts:100](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/security/pdf-security.ts#L100)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### options

[`SecurityOptions`](../wiki/@chr33s.pdf..Interface.SecurityOptions)

#### Returns

`PDFSecurity`
