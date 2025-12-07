[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFOperator

# Class: PDFOperator

Defined in: [packages/pdf/src/core/operators/pdf-operator.ts:14](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/operators/pdf-operator.ts#L14)

## Methods

### clone()

> **clone**(`context?`): `PDFOperator`

Defined in: [packages/pdf/src/core/operators/pdf-operator.ts:25](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/operators/pdf-operator.ts#L25)

#### Parameters

##### context?

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFOperator`

***

### copyBytesInto()

> **copyBytesInto**(`buffer`, `offset`): `number`

Defined in: [packages/pdf/src/core/operators/pdf-operator.ts:53](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/operators/pdf-operator.ts#L53)

#### Parameters

##### buffer

`Uint8Array`

##### offset

`number`

#### Returns

`number`

***

### sizeInBytes()

> **sizeInBytes**(): `number`

Defined in: [packages/pdf/src/core/operators/pdf-operator.ts:43](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/operators/pdf-operator.ts#L43)

#### Returns

`number`

***

### toString()

> **toString**(): `string`

Defined in: [packages/pdf/src/core/operators/pdf-operator.ts:34](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/operators/pdf-operator.ts#L34)

#### Returns

`string`

***

### of()

> `static` **of**(`name`, `args?`): `PDFOperator`

Defined in: [packages/pdf/src/core/operators/pdf-operator.ts:15](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/operators/pdf-operator.ts#L15)

#### Parameters

##### name

`PDFOperatorName`

##### args?

`PDFOperatorArg`[]

#### Returns

`PDFOperator`
