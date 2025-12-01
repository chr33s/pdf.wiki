[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Boolean

# Class: Boolean

Defined in: [boolean.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/boolean.ts#L5)

## Extends

- [`Base`](../wiki/Restructure.Class.Base)\<`boolean`\>

## Constructors

### Constructor

> **new Boolean**(`type`): `BooleanT`

Defined in: [boolean.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/boolean.ts#L8)

#### Parameters

##### type

`any`

#### Returns

`BooleanT`

#### Overrides

[`Base`](../wiki/Restructure.Class.Base).[`constructor`](../wiki/Restructure.Class.Base#constructor)

## Properties

### type

> **type**: `any`

Defined in: [boolean.ts:6](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/boolean.ts#L6)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `boolean`

Defined in: [boolean.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/boolean.ts#L13)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`boolean`

***

### encode()

> **encode**(`stream`, `value`, `parent?`): `void`

Defined in: [boolean.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/boolean.ts#L21)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`boolean`

##### parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `boolean`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`boolean`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`fromBuffer`](../wiki/Restructure.Class.Base#frombuffer)

***

### size()

> **size**(`value?`, `parent?`): `number`

Defined in: [boolean.ts:17](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/boolean.ts#L17)

#### Parameters

##### value?

`any`

##### parent?

`any`

#### Returns

`number`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`boolean`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`toBuffer`](../wiki/Restructure.Class.Base#tobuffer)
