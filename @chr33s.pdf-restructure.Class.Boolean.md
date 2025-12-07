[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Boolean

# Class: Boolean

Defined in: [boolean.ts:5](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/boolean.ts#L5)

## Extends

- [`Base`](../wiki/@chr33s.pdf-restructure.Class.Base)\<`boolean`\>

## Constructors

### Constructor

> **new Boolean**(`type`): `BooleanT`

Defined in: [boolean.ts:8](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/boolean.ts#L8)

#### Parameters

##### type

`any`

#### Returns

`BooleanT`

#### Overrides

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Base#constructor)

## Properties

### type

> **type**: `any`

Defined in: [boolean.ts:6](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/boolean.ts#L6)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `boolean`

Defined in: [boolean.ts:13](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/boolean.ts#L13)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`boolean`

***

### encode()

> **encode**(`stream`, `value`, `parent?`): `void`

Defined in: [boolean.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/boolean.ts#L21)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### value

`boolean`

##### parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `boolean`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`boolean`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#frombuffer)

***

### size()

> **size**(`value?`, `parent?`): `number`

Defined in: [boolean.ts:17](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/boolean.ts#L17)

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

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`boolean`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#tobuffer)
