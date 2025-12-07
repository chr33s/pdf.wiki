[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / NumberT

# Class: NumberT

Defined in: [number.ts:5](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/number.ts#L5)

## Extends

- [`Base`](../wiki/@chr33s.pdf-restructure.Class.Base)\<`number`\>

## Extended by

- [`Fixed`](../wiki/@chr33s.pdf-restructure.Class.Fixed)

## Constructors

### Constructor

> **new NumberT**(`type`, `endian`): `NumberT`

Defined in: [number.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/number.ts#L10)

#### Parameters

##### type

`string`

##### endian

`"BE"` | `"LE"`

#### Returns

`NumberT`

#### Overrides

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Base#constructor)

## Properties

### endian

> **endian**: `"BE"` \| `"LE"`

Defined in: [number.ts:8](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/number.ts#L8)

***

### type

> **type**: `string`

Defined in: [number.ts:7](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/number.ts#L7)

## Methods

### decode()

> **decode**(`stream`): `number`

Defined in: [number.ts:28](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/number.ts#L28)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

#### Returns

`number`

***

### encode()

> **encode**(`stream`, `value`): `void`

Defined in: [number.ts:32](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/number.ts#L32)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### value

`number`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `number`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`number`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#frombuffer)

***

### size()

> **size**(): `number`

Defined in: [number.ts:20](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/number.ts#L20)

#### Returns

`number`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`number`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#tobuffer)
