[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Enum

# Class: Enum\<T\>

Defined in: [enum.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/enum.ts#L5)

## Extends

- [`Base`](../wiki/Restructure.Class.Base)\<`T`\>

## Type Parameters

### T

`T` = `unknown`

## Constructors

### Constructor

> **new Enum**\<`T`\>(`type`, `options`): `Enum`\<`T`\>

Defined in: [enum.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/enum.ts#L9)

#### Parameters

##### type

`any`

##### options

`T`[] = `[]`

#### Returns

`Enum`\<`T`\>

#### Overrides

[`Base`](../wiki/Restructure.Class.Base).[`constructor`](../wiki/Restructure.Class.Base#constructor)

## Properties

### options

> **options**: `T`[]

Defined in: [enum.ts:7](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/enum.ts#L7)

***

### type

> **type**: `any`

Defined in: [enum.ts:6](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/enum.ts#L6)

## Methods

### decode()

> **decode**(`stream`): `T`

Defined in: [enum.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/enum.ts#L15)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

#### Returns

`T`

***

### encode()

> **encode**(`stream`, `value`): `void`

Defined in: [enum.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/enum.ts#L24)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`T`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `T`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`T`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`fromBuffer`](../wiki/Restructure.Class.Base#frombuffer)

***

### size()

> **size**(): `number`

Defined in: [enum.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/enum.ts#L20)

#### Returns

`number`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`T`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`toBuffer`](../wiki/Restructure.Class.Base#tobuffer)
