[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Buffer

# Class: Buffer

Defined in: [buffer.ts:7](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/buffer.ts#L7)

## Extends

- [`Base`](../wiki/Restructure.Class.Base)\<`Uint8Array`\>

## Constructors

### Constructor

> **new Buffer**(`length`): `BufferT`

Defined in: [buffer.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/buffer.ts#L10)

#### Parameters

##### length

[`LengthLike`](../wiki/Restructure.TypeAlias.LengthLike)

#### Returns

`BufferT`

#### Overrides

[`Base`](../wiki/Restructure.Class.Base).[`constructor`](../wiki/Restructure.Class.Base#constructor)

## Properties

### length

> **length**: [`LengthLike`](../wiki/Restructure.TypeAlias.LengthLike)

Defined in: [buffer.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/buffer.ts#L8)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `Uint8Array`

Defined in: [buffer.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/buffer.ts#L15)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`Uint8Array`

***

### encode()

> **encode**(`stream`, `value`, `_parent?`): `void`

Defined in: [buffer.ts:33](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/buffer.ts#L33)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`Uint8Array`

##### \_parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `Uint8Array`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`fromBuffer`](../wiki/Restructure.Class.Base#frombuffer)

***

### size()

> **size**(`value?`, `parent?`): `number`

Defined in: [buffer.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/buffer.ts#L20)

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

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`Uint8Array`

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`toBuffer`](../wiki/Restructure.Class.Base#tobuffer)
