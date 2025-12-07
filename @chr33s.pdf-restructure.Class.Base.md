[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-restructure](../wiki/@chr33s.pdf-restructure) / Base

# Abstract Class: Base\<T\>

Defined in: [base.ts:4](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/base.ts#L4)

## Extended by

- [`NumberT`](../wiki/@chr33s.pdf-restructure.Class.NumberT)
- [`Pointer`](../wiki/@chr33s.pdf-restructure.Class.Pointer)
- [`Array`](../wiki/@chr33s.pdf-restructure.Class.Array)
- [`Bitfield`](../wiki/@chr33s.pdf-restructure.Class.Bitfield)
- [`Boolean`](../wiki/@chr33s.pdf-restructure.Class.Boolean)
- [`Buffer`](../wiki/@chr33s.pdf-restructure.Class.Buffer)
- [`Enum`](../wiki/@chr33s.pdf-restructure.Class.Enum)
- [`Optional`](../wiki/@chr33s.pdf-restructure.Class.Optional)
- [`Reserved`](../wiki/@chr33s.pdf-restructure.Class.Reserved)
- [`String`](../wiki/@chr33s.pdf-restructure.Class.String)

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

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`T`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`T`

#### Returns

`Uint8Array`
