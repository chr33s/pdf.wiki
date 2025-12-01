[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / NumberT

# Class: NumberT

Defined in: [number.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L5)

## Extends

- [`Base`](../wiki/Restructure.Class.Base)\<`number`\>

## Extended by

- [`Fixed`](../wiki/Restructure.Class.Fixed)

## Constructors

### Constructor

> **new NumberT**(`type`, `endian`): `NumberT`

Defined in: [number.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L10)

#### Parameters

##### type

`string`

##### endian

`"BE"` | `"LE"`

#### Returns

`NumberT`

#### Overrides

[`Base`](../wiki/Restructure.Class.Base).[`constructor`](../wiki/Restructure.Class.Base#constructor)

## Properties

### endian

> **endian**: `"BE"` \| `"LE"`

Defined in: [number.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L8)

***

### type

> **type**: `string`

Defined in: [number.ts:7](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L7)

## Methods

### decode()

> **decode**(`stream`): `number`

Defined in: [number.ts:28](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L28)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

#### Returns

`number`

***

### encode()

> **encode**(`stream`, `value`): `void`

Defined in: [number.ts:32](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L32)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`number`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `number`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`number`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`fromBuffer`](../wiki/Restructure.Class.Base#frombuffer)

***

### size()

> **size**(): `number`

Defined in: [number.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L20)

#### Returns

`number`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`number`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`toBuffer`](../wiki/Restructure.Class.Base#tobuffer)
