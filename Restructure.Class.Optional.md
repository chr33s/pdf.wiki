[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Optional

# Class: Optional\<T\>

Defined in: [optional.ts:7](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/optional.ts#L7)

## Extends

- [`Base`](../wiki/Restructure.Class.Base)\<`T` \| `undefined`\>

## Type Parameters

### T

`T` = `unknown`

## Constructors

### Constructor

> **new Optional**\<`T`\>(`type`, `condition`): `Optional`\<`T`\>

Defined in: [optional.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/optional.ts#L11)

#### Parameters

##### type

`any`

##### condition

`Condition` = `true`

#### Returns

`Optional`\<`T`\>

#### Overrides

[`Base`](../wiki/Restructure.Class.Base).[`constructor`](../wiki/Restructure.Class.Base#constructor)

## Properties

### condition

> **condition**: `Condition`

Defined in: [optional.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/optional.ts#L9)

***

### type

> **type**: `any`

Defined in: [optional.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/optional.ts#L8)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `T` \| `undefined`

Defined in: [optional.ts:25](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/optional.ts#L25)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`T` \| `undefined`

***

### encode()

> **encode**(`stream`, `value`, `parent?`): `void`

Defined in: [optional.ts:41](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/optional.ts#L41)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`T`

##### parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `T` \| `undefined`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`T` \| `undefined`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`fromBuffer`](../wiki/Restructure.Class.Base#frombuffer)

***

### size()

> **size**(`value?`, `parent?`): `number`

Defined in: [optional.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/optional.ts#L33)

#### Parameters

##### value?

`T`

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

`T` | `undefined`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`toBuffer`](../wiki/Restructure.Class.Base#tobuffer)
