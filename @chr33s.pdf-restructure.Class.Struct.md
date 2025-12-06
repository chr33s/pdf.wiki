[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Struct

# Class: Struct\<T\>

Defined in: [struct.ts:16](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L16)

## Extended by

- [`VersionedStruct`](../wiki/@chr33s.pdf-restructure.Class.VersionedStruct)

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `any`\> = `Record`\<`string`, `any`\>

## Constructors

### Constructor

> **new Struct**\<`T`\>(`fields`): `Struct`\<`T`\>

Defined in: [struct.ts:21](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L21)

#### Parameters

##### fields

`FieldMap` = `{}`

#### Returns

`Struct`\<`T`\>

## Properties

### fields

> **fields**: `FieldMap`

Defined in: [struct.ts:19](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L19)

***

### preEncode()?

> `optional` **preEncode**: (`this`, `stream?`) => `void`

Defined in: [struct.ts:18](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L18)

#### Parameters

##### this

`T`

##### stream?

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

#### Returns

`void`

***

### process()?

> `optional` **process**: (`this`, `stream`) => `void`

Defined in: [struct.ts:17](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L17)

#### Parameters

##### this

`T`

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

#### Returns

`void`

## Methods

### \_parseFields()

> `protected` **\_parseFields**(`stream`, `target`, `fields`): `void`

Defined in: [struct.ts:47](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L47)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### target

`Record`\<`string`, `any`\>

##### fields

`FieldMap`

#### Returns

`void`

***

### \_setup()

> `protected` **\_setup**(`stream`, `parent`, `length`): `Record`\<`string`, `any`\>

Defined in: [struct.ts:34](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L34)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent

`any`

##### length

`number`

#### Returns

`Record`\<`string`, `any`\>

***

### decode()

> **decode**(`stream`, `parent?`, `length?`): `T`

Defined in: [struct.ts:25](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L25)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

##### length?

`number` = `0`

#### Returns

`T`

***

### encode()

> **encode**(`stream`, `val`, `parent?`): `void`

Defined in: [struct.ts:99](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L99)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### val

`T`

##### parent?

`any`

#### Returns

`void`

***

### size()

> **size**(`val`, `parent?`, `includePointers?`): `number`

Defined in: [struct.ts:73](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L73)

#### Parameters

##### val

`T` = `...`

##### parent?

`any`

##### includePointers?

`boolean` = `true`

#### Returns

`number`
