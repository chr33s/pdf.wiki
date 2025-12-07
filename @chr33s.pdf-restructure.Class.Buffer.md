[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Buffer

# Class: Buffer

Defined in: [buffer.ts:7](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/buffer.ts#L7)

## Extends

- [`Base`](../wiki/@chr33s.pdf-restructure.Class.Base)\<`Uint8Array`\>

## Constructors

### Constructor

> **new Buffer**(`length`): `BufferT`

Defined in: [buffer.ts:10](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/buffer.ts#L10)

#### Parameters

##### length

[`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike)

#### Returns

`BufferT`

#### Overrides

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`constructor`](../wiki/@chr33s.pdf-restructure.Class.Base#constructor)

## Properties

### length

> **length**: [`LengthLike`](../wiki/@chr33s.pdf-restructure.TypeAlias.LengthLike)

Defined in: [buffer.ts:8](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/buffer.ts#L8)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `Uint8Array`

Defined in: [buffer.ts:15](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/buffer.ts#L15)

#### Parameters

##### stream

[`DecodeStream`](../wiki/@chr33s.pdf-restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`Uint8Array`

***

### encode()

> **encode**(`stream`, `value`, `_parent?`): `void`

Defined in: [buffer.ts:33](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/buffer.ts#L33)

#### Parameters

##### stream

[`EncodeStream`](../wiki/@chr33s.pdf-restructure.Class.EncodeStream)

##### value

`Uint8Array`

##### \_parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `Uint8Array`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`fromBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#frombuffer)

***

### size()

> **size**(`value?`, `parent?`): `number`

Defined in: [buffer.ts:20](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/restructure/src/buffer.ts#L20)

#### Parameters

##### value?

`Uint8Array`\<`ArrayBufferLike`\>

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

`Uint8Array`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/@chr33s.pdf-restructure.Class.Base).[`toBuffer`](../wiki/@chr33s.pdf-restructure.Class.Base#tobuffer)
