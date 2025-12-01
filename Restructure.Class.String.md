[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / String

# Class: String

Defined in: [string.ts:77](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/string.ts#L77)

## Extends

- [`Base`](../wiki/Restructure.Class.Base)\<`string` \| `Uint8Array`\>

## Constructors

### Constructor

> **new String**(`length?`, `encoding?`): `StringT`

Defined in: [string.ts:81](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/string.ts#L81)

#### Parameters

##### length?

[`LengthLike`](../wiki/Restructure.TypeAlias.LengthLike)

##### encoding?

`EncodingResolver` = `"ascii"`

#### Returns

`StringT`

#### Overrides

[`Base`](../wiki/Restructure.Class.Base).[`constructor`](../wiki/Restructure.Class.Base#constructor)

## Properties

### encoding

> **encoding**: `EncodingResolver`

Defined in: [string.ts:79](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/string.ts#L79)

***

### length?

> `optional` **length**: [`LengthLike`](../wiki/Restructure.TypeAlias.LengthLike)

Defined in: [string.ts:78](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/string.ts#L78)

## Methods

### decode()

> **decode**(`stream`, `parent?`): `string` \| `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [string.ts:87](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/string.ts#L87)

#### Parameters

##### stream

[`DecodeStream`](../wiki/Restructure.Class.DecodeStream)

##### parent?

`any`

#### Returns

`string` \| `Uint8Array`\<`ArrayBufferLike`\>

***

### encode()

> **encode**(`stream`, `value`, `parent?`): `void`

Defined in: [string.ts:136](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/string.ts#L136)

#### Parameters

##### stream

[`EncodeStream`](../wiki/Restructure.Class.EncodeStream)

##### value

`string`

##### parent?

`any`

#### Returns

`void`

***

### fromBuffer()

> **fromBuffer**(`buffer`): `string` \| `Uint8Array`\<`ArrayBufferLike`\>

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`string` \| `Uint8Array`\<`ArrayBufferLike`\>

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`fromBuffer`](../wiki/Restructure.Class.Base#frombuffer)

***

### size()

> **size**(`value?`, `parent?`): `number`

Defined in: [string.ts:117](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/string.ts#L117)

#### Parameters

##### value?

`string`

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

`string` | `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`Uint8Array`

#### Inherited from

[`Base`](../wiki/Restructure.Class.Base).[`toBuffer`](../wiki/Restructure.Class.Base#tobuffer)
