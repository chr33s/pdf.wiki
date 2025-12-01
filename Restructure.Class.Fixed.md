[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Fixed

# Class: Fixed

Defined in: [number.ts:66](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L66)

## Extends

- [`NumberT`](../wiki/Restructure.Class.NumberT)

## Constructors

### Constructor

> **new Fixed**(`size`, `endian`, `fracBits`): `Fixed`

Defined in: [number.ts:69](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L69)

#### Parameters

##### size

`number`

##### endian

`"BE"` | `"LE"`

##### fracBits

`number` = `...`

#### Returns

`Fixed`

#### Overrides

[`NumberT`](../wiki/Restructure.Class.NumberT).[`constructor`](../wiki/Restructure.Class.NumberT#constructor)

## Properties

### endian

> **endian**: `"BE"` \| `"LE"`

Defined in: [number.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L8)

#### Inherited from

[`NumberT`](../wiki/Restructure.Class.NumberT).[`endian`](../wiki/Restructure.Class.NumberT#endian)

***

### type

> **type**: `string`

Defined in: [number.ts:7](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L7)

#### Inherited from

[`NumberT`](../wiki/Restructure.Class.NumberT).[`type`](../wiki/Restructure.Class.NumberT#type)

## Methods

### decode()

> **decode**(`stream`): `number`

Defined in: [number.ts:74](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L74)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

#### Returns

`number`

#### Overrides

[`NumberT`](../wiki/Restructure.Class.NumberT).[`decode`](../wiki/Restructure.Class.NumberT#decode)

***

### encode()

> **encode**(`stream`, `value`): `void`

Defined in: [number.ts:78](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L78)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`number`

#### Returns

`void`

#### Overrides

[`NumberT`](../wiki/Restructure.Class.NumberT).[`encode`](../wiki/Restructure.Class.NumberT#encode)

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

[`NumberT`](../wiki/Restructure.Class.NumberT).[`fromBuffer`](../wiki/Restructure.Class.NumberT#frombuffer)

***

### size()

> **size**(): `number`

Defined in: [number.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/number.ts#L20)

#### Returns

`number`

#### Inherited from

[`NumberT`](../wiki/Restructure.Class.NumberT).[`size`](../wiki/Restructure.Class.NumberT#size)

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

[`NumberT`](../wiki/Restructure.Class.NumberT).[`toBuffer`](../wiki/Restructure.Class.NumberT#tobuffer)
