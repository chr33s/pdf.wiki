[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Pointer

# Class: Pointer

Defined in: [pointer.ts:16](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L16)

## Extends

- [`Base`](../wiki/@chr33s.pdf-restructure.Class.Base)\<`any`\>

## Constructors

### Constructor

> **new Pointer**(`offsetType`, `type`, `options`): `Pointer`

Defined in: [pointer.ts:23](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L23)

#### Parameters

##### offsetType

`any`

##### type

`any`

##### options

[`PointerOptions`](../wiki/@chr33s.pdf-restructure.Interface.PointerOptions) = `{}`

#### Returns

`Pointer`

#### Overrides

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Base#constructor)

## Properties

### offsetType

> **offsetType**: `any`

Defined in: [pointer.ts:21](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L21)

***

### options

> **options**: `Required`\<`Omit`\<[`PointerOptions`](../wiki/@chr33s.pdf-restructure.Interface.PointerOptions), `"relativeTo"`\>\> & `object`

Defined in: [pointer.ts:17](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L17)

#### Type Declaration

##### relativeTo?

> `optional` **relativeTo**: `string` \| (`ctx`) => `number`

***

### type

> **type**: `any`

Defined in: [pointer.ts:20](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L20)

## Methods

### decode()

> **decode**(`stream`, `ctx`): `any`

Defined in: [pointer.ts:49](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L49)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### ctx

`any`

#### Returns

`any`

***

### encode()

> **encode**(`stream`, `val`, `ctx`): `void`

Defined in: [pointer.ts:142](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L142)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### val

`any`

##### ctx

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `any`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`any`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#frombuffer)

***

### size()

> **size**(`val?`, `ctx?`): `number`

Defined in: [pointer.ts:108](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/pointer.ts#L108)

#### Parameters

##### val?

`any`

##### ctx?

`any`

#### Returns

`number`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`any`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#tobuffer)
