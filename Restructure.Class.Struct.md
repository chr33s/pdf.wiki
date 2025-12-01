[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Struct

# Class: Struct\<T\>

Defined in: [struct.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L16)

## Extended by

- [`VersionedStruct`](../wiki/Restructure.Class.VersionedStruct)

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `any`\> = `Record`\<`string`, `any`\>

## Constructors

### Constructor

> **new Struct**\<`T`\>(`fields`): `Struct`\<`T`\>

Defined in: [struct.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L21)

#### Parameters

##### fields

`FieldMap` = `{}`

#### Returns

`Struct`\<`T`\>

## Properties

### fields

> **fields**: `FieldMap`

Defined in: [struct.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L19)

***

### preEncode()?

> `optional` **preEncode**: (`this`, `stream?`) => `void`

Defined in: [struct.ts:18](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L18)

#### Parameters

##### this

`T`

##### stream?

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

#### Returns

`void`

***

### process()?

> `optional` **process**: (`this`, `stream`) => `void`

Defined in: [struct.ts:17](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L17)

#### Parameters

##### this

`T`

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

#### Returns

`void`

## Methods

### \_parseFields()

> `protected` **\_parseFields**(`stream`, `target`, `fields`): `void`

Defined in: [struct.ts:47](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L47)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### target

`Record`\<`string`, `any`\>

##### fields

`FieldMap`

#### Returns

`void`

***

### \_setup()

> `protected` **\_setup**(`stream`, `parent`, `length`): `Record`\<`string`, `any`\>

Defined in: [struct.ts:34](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L34)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent

`any`

##### length

`number`

#### Returns

`Record`\<`string`, `any`\>

***

### decode()

> **decode**(`stream`, `parent?`, `length?`): `T`

Defined in: [struct.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L25)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent?

`any`

##### length?

`number` = `0`

#### Returns

`T`

***

### encode()

> **encode**(`stream`, `val`, `parent?`): `void`

Defined in: [struct.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L99)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### val

`T`

##### parent?

`any`

#### Returns

`void`

***

### size()

> **size**(`val`, `parent?`, `includePointers?`): `number`

Defined in: [struct.ts:73](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L73)

#### Parameters

##### val

`T` = `...`

##### parent?

`any`

##### includePointers?

`boolean` = `true`

#### Returns

`number`
