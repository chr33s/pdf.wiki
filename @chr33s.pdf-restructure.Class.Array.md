[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Array

# Class: Array\<T, TResult\>

Defined in: [array.ts:9](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L9)

## Extends

- [`Base`](../wiki/@chr33s.pdf-restructure.Class.Base)\<`TResult`\>

## Extended by

- [`LazyArray`](../wiki/@chr33s.pdf-restructure.Class.LazyArray)

## Type Parameters

### T

`T` = `unknown`

### TResult

`TResult` = `T`[]

## Constructors

### Constructor

> **new Array**\<`T`, `TResult`\>(`type`, `length?`, `lengthType?`): `ArrayT`\<`T`, `TResult`\>

Defined in: [array.ts:14](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L14)

#### Parameters

##### type

`any`

##### length?

[`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike)

##### lengthType?

`LengthType` = `"count"`

#### Returns

`ArrayT`\<`T`, `TResult`\>

#### Overrides

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Base#constructor)

## Properties

### length?

> `optional` **length**: [`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike)

Defined in: [array.ts:11](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L11)

***

### lengthType

> **lengthType**: `LengthType`

Defined in: [array.ts:12](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L12)

***

### type

> **type**: `any`

Defined in: [array.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L10)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `TResult`

Defined in: [array.ts:21](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L21)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`TResult`

***

### encode()

> **encode**(`stream`, `array`, `parent?`): `void`

Defined in: [array.ts:87](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L87)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### array

`T`[]

##### parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `TResult`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`TResult`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#frombuffer)

***

### size()

> **size**(`array?`, `ctx?`, `includePointers?`): `number`

Defined in: [array.ts:63](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/array.ts#L63)

#### Parameters

##### array?

`T`[]

##### ctx?

`any`

##### includePointers?

`boolean` = `true`

#### Returns

`number`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`TResult`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#tobuffer)
