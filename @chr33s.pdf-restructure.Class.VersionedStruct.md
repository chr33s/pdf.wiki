[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / VersionedStruct

# Class: VersionedStruct

Defined in: [versioned-struct.ts:21](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/versioned-struct.ts#L21)

## Extends

- [`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct)

## Constructors

### Constructor

> **new VersionedStruct**(`type`, `versions`): `VersionedStruct`

Defined in: [versioned-struct.ts:25](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/versioned-struct.ts#L25)

#### Parameters

##### type

`any`

##### versions

`VersionDefinitions` = `{}`

#### Returns

`VersionedStruct`

#### Overrides

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Struct#constructor)

## Properties

### fields

> **fields**: `FieldMap`

Defined in: [struct.ts:19](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/struct.ts#L19)

#### Inherited from

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`fields`](../wiki/@chr33s.pdf-restructure.Class.Struct#fields)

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

#### Inherited from

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`preEncode`](../wiki/@chr33s.pdf-restructure.Class.Struct#preencode)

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

#### Inherited from

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`process`](../wiki/@chr33s.pdf-restructure.Class.Struct#process)

***

### type

> **type**: `any`

Defined in: [versioned-struct.ts:22](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/versioned-struct.ts#L22)

***

### versions

> **versions**: `VersionDefinitions`

Defined in: [versioned-struct.ts:23](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/versioned-struct.ts#L23)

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

#### Inherited from

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`_parseFields`](../wiki/@chr33s.pdf-restructure.Class.Struct#_parsefields)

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

#### Inherited from

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`_setup`](../wiki/@chr33s.pdf-restructure.Class.Struct#_setup)

***

### decode()

> **decode**(`stream`, `parent?`, `length?`): `any`

Defined in: [versioned-struct.ts:40](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/versioned-struct.ts#L40)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

##### length?

`number` = `0`

#### Returns

`any`

#### Overrides

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`decode`](../wiki/@chr33s.pdf-restructure.Class.Struct#decode)

***

### encode()

> **encode**(`stream`, `val`, `parent?`): `void`

Defined in: [versioned-struct.ts:124](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/versioned-struct.ts#L124)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### val

`any`

##### parent?

`any`

#### Returns

`void`

#### Overrides

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`encode`](../wiki/@chr33s.pdf-restructure.Class.Struct#encode)

***

### size()

> **size**(`val`, `parent?`, `includePointers?`): `number`

Defined in: [versioned-struct.ts:71](https://github.com/chr33s/pdf/blob/d04d3a2f384c56c2dbc02398f02249b37aae4ecf/packages/restructure/src/versioned-struct.ts#L71)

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

[`Struct`](../wiki/@chr33s.pdf-restructure.Class.Struct).[`size`](../wiki/@chr33s.pdf-restructure.Class.Struct#size)
