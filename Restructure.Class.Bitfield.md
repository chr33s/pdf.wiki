[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Bitfield

# Class: Bitfield

Defined in: [bitfield.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/bitfield.ts#L5)

## Extends

- [`Base`](../wiki/Restructure.Class.Base)\<`Record`\<`string`, `boolean`\>\>

## Constructors

### Constructor

> **new Bitfield**(`type`, `flags`): `Bitfield`

Defined in: [bitfield.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/bitfield.ts#L9)

#### Parameters

##### type

`any`

##### flags

(`string` \| `null` \| `undefined`)[] = `[]`

#### Returns

`Bitfield`

#### Overrides

[`Base`](../wiki/Restructure.Class.Base).[`constructor`](../wiki/Restructure.Class.Base#constructor)

## Properties

### flags

> **flags**: (`string` \| `null` \| `undefined`)[]

Defined in: [bitfield.ts:7](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/bitfield.ts#L7)

***

### type

> **type**: `any`

Defined in: [bitfield.ts:6](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/bitfield.ts#L6)

## Methods

### decode()

> **decode**(`stream`): `Record`\<`string`, `boolean`\>

Defined in: [bitfield.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/bitfield.ts#L15)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

#### Returns

`Record`\<`string`, `boolean`\>

***

### encode()

> **encode**(`stream`, `keys`): `void`

Defined in: [bitfield.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/bitfield.ts#L33)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### keys

`Record`\<`string`, `boolean`\>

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

Defined in: [bitfield.ts:29](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/bitfield.ts#L29)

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
