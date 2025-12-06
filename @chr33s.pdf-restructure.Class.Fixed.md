[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Fixed

# Class: Fixed

Defined in: [number.ts:66](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/number.ts#L66)

## Extends

- [`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT)

## Constructors

### Constructor

> **new Fixed**(`size`, `endian`, `fracBits`): `Fixed`

Defined in: [number.ts:69](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/number.ts#L69)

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

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.NumberT#constructor)

## Properties

### endian

> **endian**: `"BE"` \| `"LE"`

Defined in: [number.ts:8](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/number.ts#L8)

#### Inherited from

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`endian`](../wiki/@chr33s.pdf-restructure.Class.NumberT#endian)

***

### type

> **type**: `string`

Defined in: [number.ts:7](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/number.ts#L7)

#### Inherited from

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`type`](../wiki/@chr33s.pdf-restructure.Class.NumberT#type)

## Methods

### decode()

> **decode**(`stream`): `number`

Defined in: [number.ts:74](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/number.ts#L74)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

#### Returns

`number`

#### Overrides

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`decode`](../wiki/@chr33s.pdf-restructure.Class.NumberT#decode)

***

### encode()

> **encode**(`stream`, `value`): `void`

Defined in: [number.ts:78](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/number.ts#L78)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### value

`number`

#### Returns

`void`

#### Overrides

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`encode`](../wiki/@chr33s.pdf-restructure.Class.NumberT#encode)

***

### fromBuffer()

> **fromBuffer**(`buffer`): `number`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`number`

#### Inherited from

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.NumberT#frombuffer)

***

### size()

> **size**(): `number`

Defined in: [number.ts:20](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/number.ts#L20)

#### Returns

`number`

#### Inherited from

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`size`](../wiki/@chr33s.pdf-restructure.Class.NumberT#size)

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`number`

#### Returns

`Uint8Array`

#### Inherited from

[`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.NumberT#tobuffer)
