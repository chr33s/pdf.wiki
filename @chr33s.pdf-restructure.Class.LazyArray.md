[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / LazyArray

# Class: LazyArray\<T\>

Defined in: [lazy-array.ts:62](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/lazy-array.ts#L62)

## Extends

- [`Array`](../wiki/@chr33s.pdf-restructure.Class.Array)\<`T`, `LazyArray`\<`T`\>\>

## Type Parameters

### T

`T` = `unknown`

## Constructors

### Constructor

> **new LazyArray**\<`T`\>(`type`, `length?`, `lengthType?`): `LazyArrayT`\<`T`\>

Defined in: [array.ts:14](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/array.ts#L14)

#### Parameters

##### type

`any`

##### length?

[`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike)

##### lengthType?

`LengthType` = `"count"`

#### Returns

`LazyArrayT`\<`T`\>

#### Inherited from

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Array#constructor)

## Properties

### length?

> `optional` **length**: [`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike)

Defined in: [array.ts:11](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/array.ts#L11)

#### Inherited from

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`length`](../wiki/@chr33s.pdf-restructure.Class.Array#length)

***

### lengthType

> **lengthType**: `LengthType`

Defined in: [array.ts:12](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/array.ts#L12)

#### Inherited from

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`lengthType`](../wiki/@chr33s.pdf-restructure.Class.Array#lengthtype)

***

### type

> **type**: `any`

Defined in: [array.ts:10](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/array.ts#L10)

#### Inherited from

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`type`](../wiki/@chr33s.pdf-restructure.Class.Array#type)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `LazyArray`\<`T`\>

Defined in: [lazy-array.ts:63](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/lazy-array.ts#L63)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`LazyArray`\<`T`\>

#### Overrides

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`decode`](../wiki/@chr33s.pdf-restructure.Class.Array#decode)

***

### encode()

> **encode**(`stream`, `value`, `ctx?`): `void`

Defined in: [lazy-array.ts:87](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/lazy-array.ts#L87)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### value

`LazyArray`\<`T`\> | `T`[]

##### ctx?

`any`

#### Returns

`void`

#### Overrides

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`encode`](../wiki/@chr33s.pdf-restructure.Class.Array#encode)

***

### fromBuffer()

> **fromBuffer**(`buffer`): `LazyArray`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`LazyArray`

#### Inherited from

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Array#frombuffer)

***

### size()

> **size**(`value?`, `ctx?`): `number`

Defined in: [lazy-array.ts:82](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/lazy-array.ts#L82)

#### Parameters

##### value?

`LazyArray`\<`T`\> | `T`[]

##### ctx?

`any`

#### Returns

`number`

#### Overrides

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`size`](../wiki/@chr33s.pdf-restructure.Class.Array#size)

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`LazyArray`

#### Returns

`Uint8Array`

#### Inherited from

[`Array`](../wiki/@chr33s.pdf-restructure.Class.Array).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Array#tobuffer)
