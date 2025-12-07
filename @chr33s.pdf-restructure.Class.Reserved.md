[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Reserved

# Class: Reserved

Defined in: [reserved.ts:6](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/reserved.ts#L6)

## Extends

- [`Base`](../wiki/@chr33s.pdf-restructure.Class.Base)\<`void`\>

## Constructors

### Constructor

> **new Reserved**(`type`, `count`): `Reserved`

Defined in: [reserved.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/reserved.ts#L10)

#### Parameters

##### type

`any`

##### count

[`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike) = `1`

#### Returns

`Reserved`

#### Overrides

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Base#constructor)

## Properties

### count

> **count**: [`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike)

Defined in: [reserved.ts:8](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/reserved.ts#L8)

***

### type

> **type**: `any`

Defined in: [reserved.ts:7](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/reserved.ts#L7)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `undefined`

Defined in: [reserved.ts:16](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/reserved.ts#L16)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`undefined`

***

### encode()

> **encode**(`stream`, `_val?`, `parent?`): `void`

Defined in: [reserved.ts:26](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/reserved.ts#L26)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### \_val?

`any`

##### parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `void`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`void`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#frombuffer)

***

### size()

> **size**(`_data?`, `parent?`): `number`

Defined in: [reserved.ts:21](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/reserved.ts#L21)

#### Parameters

##### \_data?

`any`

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

`void`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#tobuffer)
