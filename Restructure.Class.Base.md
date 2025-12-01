[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/Restructure) / Base

# Abstract Class: Base\<T\>

Defined in: [base.ts:4](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L4)

## Extended by

- [`NumberT`](../wiki/Restructure.Class.NumberT)
- [`Pointer`](../wiki/Restructure.Class.Pointer)
- [`Array`](../wiki/Restructure.Class.Array)
- [`Bitfield`](../wiki/Restructure.Class.Bitfield)
- [`Boolean`](../wiki/Restructure.Class.Boolean)
- [`Buffer`](../wiki/Restructure.Class.Buffer)
- [`Enum`](../wiki/Restructure.Class.Enum)
- [`Optional`](../wiki/Restructure.Class.Optional)
- [`Reserved`](../wiki/Restructure.Class.Reserved)
- [`String`](../wiki/Restructure.Class.String)

## Type Parameters

### T

`T` = `unknown`

## Constructors

### Constructor

> **new Base**\<`T`\>(): `Base`\<`T`\>

#### Returns

`Base`\<`T`\>

## Methods

### fromBuffer()

> **fromBuffer**(`buffer`): `T`

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`T`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`T`

#### Returns

`Uint8Array`
