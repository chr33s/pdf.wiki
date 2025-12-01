[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / LazyArray

# Class: LazyArray\<T\>

Defined in: [lazy-array.ts:62](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/lazy-array.ts#L62)

## Extends

- [`Array`](../wiki/Restructure.Class.Array)\<`T`, `LazyArray`\<`T`\>\>

## Type Parameters

### T

`T` = `unknown`

## Constructors

### Constructor

> **new LazyArray**\<`T`\>(`type`, `length?`, `lengthType?`): `LazyArrayT`\<`T`\>

Defined in: [array.ts:14](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/array.ts#L14)

#### Parameters

##### type

`any`

##### length?

[`LengthLike`](../wiki/Restructure.TypeAlias.LengthLike)

##### lengthType?

`LengthType` = `"count"`

#### Returns

`LazyArrayT`\<`T`\>

#### Inherited from

[`Array`](../wiki/Restructure.Class.Array).[`constructor`](../wiki/Restructure.Class.Array#constructor)

## Properties

### length?

> `optional` **length**: [`LengthLike`](../wiki/Restructure.TypeAlias.LengthLike)

Defined in: [array.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/array.ts#L11)

#### Inherited from

[`Array`](../wiki/Restructure.Class.Array).[`length`](../wiki/Restructure.Class.Array#length)

***

### lengthType

> **lengthType**: `LengthType`

Defined in: [array.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/array.ts#L12)

#### Inherited from

[`Array`](../wiki/Restructure.Class.Array).[`lengthType`](../wiki/Restructure.Class.Array#lengthtype)

***

### type

> **type**: `any`

Defined in: [array.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/array.ts#L10)

#### Inherited from

[`Array`](../wiki/Restructure.Class.Array).[`type`](../wiki/Restructure.Class.Array#type)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `LazyArray`\<`T`\>

Defined in: [lazy-array.ts:63](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/lazy-array.ts#L63)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`LazyArray`\<`T`\>

#### Overrides

[`Array`](../wiki/Restructure.Class.Array).[`decode`](../wiki/Restructure.Class.Array#decode)

***

### encode()

> **encode**(`stream`, `value`, `ctx?`): `void`

Defined in: [lazy-array.ts:87](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/lazy-array.ts#L87)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`LazyArray`\<`T`\> | `T`[]

##### ctx?

`any`

#### Returns

`void`

#### Overrides

[`Array`](../wiki/Restructure.Class.Array).[`encode`](../wiki/Restructure.Class.Array#encode)

***

### fromBuffer()

> **fromBuffer**(`buffer`): `LazyArray`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`LazyArray`

#### Inherited from

[`Array`](../wiki/Restructure.Class.Array).[`fromBuffer`](../wiki/Restructure.Class.Array#frombuffer)

***

### size()

> **size**(`value?`, `ctx?`): `number`

Defined in: [lazy-array.ts:82](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/lazy-array.ts#L82)

#### Parameters

##### value?

`LazyArray`\<`T`\> | `T`[]

##### ctx?

`any`

#### Returns

`number`

#### Overrides

[`Array`](../wiki/Restructure.Class.Array).[`size`](../wiki/Restructure.Class.Array#size)

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`LazyArray`

#### Returns

`Uint8Array`

#### Inherited from

[`Array`](../wiki/Restructure.Class.Array).[`toBuffer`](../wiki/Restructure.Class.Array#tobuffer)
