[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / VersionedStruct

# Class: VersionedStruct

Defined in: [versioned-struct.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/versioned-struct.ts#L21)

## Extends

- [`Struct`](../wiki/Restructure.Class.Struct)

## Constructors

### Constructor

> **new VersionedStruct**(`type`, `versions`): `VersionedStruct`

Defined in: [versioned-struct.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/versioned-struct.ts#L25)

#### Parameters

##### type

`any`

##### versions

`VersionDefinitions` = `{}`

#### Returns

`VersionedStruct`

#### Overrides

[`Struct`](../wiki/Restructure.Class.Struct).[`constructor`](../wiki/Restructure.Class.Struct#constructor)

## Properties

### fields

> **fields**: `FieldMap`

Defined in: [struct.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/struct.ts#L19)

#### Inherited from

[`Struct`](../wiki/Restructure.Class.Struct).[`fields`](../wiki/Restructure.Class.Struct#fields)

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

#### Inherited from

[`Struct`](../wiki/Restructure.Class.Struct).[`preEncode`](../wiki/Restructure.Class.Struct#preencode)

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

#### Inherited from

[`Struct`](../wiki/Restructure.Class.Struct).[`process`](../wiki/Restructure.Class.Struct#process)

***

### type

> **type**: `any`

Defined in: [versioned-struct.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/versioned-struct.ts#L22)

***

### versions

> **versions**: `VersionDefinitions`

Defined in: [versioned-struct.ts:23](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/versioned-struct.ts#L23)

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

#### Inherited from

[`Struct`](../wiki/Restructure.Class.Struct).[`_parseFields`](../wiki/Restructure.Class.Struct#_parsefields)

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

#### Inherited from

[`Struct`](../wiki/Restructure.Class.Struct).[`_setup`](../wiki/Restructure.Class.Struct#_setup)

***

### decode()

> **decode**(`stream`, `parent?`, `length?`): `any`

Defined in: [versioned-struct.ts:40](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/versioned-struct.ts#L40)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent?

`any`

##### length?

`number` = `0`

#### Returns

`any`

#### Overrides

[`Struct`](../wiki/Restructure.Class.Struct).[`decode`](../wiki/Restructure.Class.Struct#decode)

***

### encode()

> **encode**(`stream`, `val`, `parent?`): `void`

Defined in: [versioned-struct.ts:124](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/versioned-struct.ts#L124)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### val

`any`

##### parent?

`any`

#### Returns

`void`

#### Overrides

[`Struct`](../wiki/Restructure.Class.Struct).[`encode`](../wiki/Restructure.Class.Struct#encode)

***

### size()

> **size**(`val`, `parent?`, `includePointers?`): `number`

Defined in: [versioned-struct.ts:71](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/versioned-struct.ts#L71)

#### Parameters

##### val

`any`

##### parent?

`any`

##### includePointers?

`boolean` = `true`

#### Returns

`number`

#### Overrides

[`Struct`](../wiki/Restructure.Class.Struct).[`size`](../wiki/Restructure.Class.Struct#size)
