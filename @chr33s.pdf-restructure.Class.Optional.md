[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Optional

# Class: Optional\<T\>

Defined in: [optional.ts:7](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/optional.ts#L7)

## Extends

- [`Base`](../wiki/@chr33s.pdf-restructure.Class.Base)\<`T` \| `undefined`\>

## Type Parameters

### T

`T` = `unknown`

## Constructors

### Constructor

> **new Optional**\<`T`\>(`type`, `condition`): `Optional`\<`T`\>

Defined in: [optional.ts:11](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/optional.ts#L11)

#### Parameters

##### type

`any`

##### condition

`Condition` = `true`

#### Returns

`Optional`\<`T`\>

#### Overrides

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Base#constructor)

## Properties

### condition

> **condition**: `Condition`

Defined in: [optional.ts:9](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/optional.ts#L9)

***

### type

> **type**: `any`

Defined in: [optional.ts:8](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/optional.ts#L8)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `T` \| `undefined`

Defined in: [optional.ts:25](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/optional.ts#L25)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`T` \| `undefined`

***

### encode()

> **encode**(`stream`, `value`, `parent?`): `void`

Defined in: [optional.ts:41](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/optional.ts#L41)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### value

`T`

##### parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `T` \| `undefined`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`T` \| `undefined`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#frombuffer)

***

### size()

> **size**(`value?`, `parent?`): `number`

Defined in: [optional.ts:33](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/optional.ts#L33)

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

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`T` | `undefined`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#tobuffer)
