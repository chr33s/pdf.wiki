[@chr33s/pdf](../wiki/Home) / [@chr33s/restructure](../wiki/@chr33s.restructure) / Base

# Abstract Class: Base\<T\>

Defined in: [base.ts:4](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/restructure/src/base.ts#L4)

## Extended by

- [`NumberT`](../wiki/@chr33s.restructure.Class.NumberT)
- [`Pointer`](../wiki/@chr33s.restructure.Class.Pointer)
- [`Array`](../wiki/@chr33s.restructure.Class.Array)
- [`Bitfield`](../wiki/@chr33s.restructure.Class.Bitfield)
- [`Boolean`](../wiki/@chr33s.restructure.Class.Boolean)
- [`Buffer`](../wiki/@chr33s.restructure.Class.Buffer)
- [`Enum`](../wiki/@chr33s.restructure.Class.Enum)
- [`Optional`](../wiki/@chr33s.restructure.Class.Optional)
- [`Reserved`](../wiki/@chr33s.restructure.Class.Reserved)
- [`String`](../wiki/@chr33s.restructure.Class.String)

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

Defined in: [base.ts:5](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/restructure/src/base.ts#L5)

#### Parameters

##### buffer

`Uint8Array`

#### Returns

`T`

***

### toBuffer()

> **toBuffer**(`value`): `Uint8Array`

Defined in: [base.ts:10](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/restructure/src/base.ts#L10)

#### Parameters

##### value

`T`

#### Returns

`Uint8Array`
