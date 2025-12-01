[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / Repeat

# Class: Repeat

Defined in: [nodes.ts:178](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L178)

Represents a repetition.
e.g. `a+`, `b*`, or `c?`

## Extends

- [`Node`](../wiki/Dfa.Class.Node)

## Constructors

### Constructor

> **new Repeat**(`expression`, `op`): `Repeat`

Defined in: [nodes.ts:182](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L182)

#### Parameters

##### expression

[`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

##### op

[`RepeatOperator`](../wiki/Dfa.TypeAlias.RepeatOperator)

#### Returns

`Repeat`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`constructor`](../wiki/Dfa.Class.Node#constructor)

## Properties

### expression

> `readonly` **expression**: [`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:179](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L179)

***

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`followpos`](../wiki/Dfa.Class.Node#followpos)

***

### op

> `readonly` **op**: [`RepeatOperator`](../wiki/Dfa.TypeAlias.RepeatOperator)

Defined in: [nodes.ts:180](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L180)

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:192](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L192)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:196](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L196)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:188](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L188)

##### Returns

`boolean`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:200](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L200)

#### Returns

`void`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`calcFollowpos`](../wiki/Dfa.Class.Node#calcfollowpos)

***

### copy()

> **copy**(): `Repeat`

Defined in: [nodes.ts:209](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L209)

#### Returns

`Repeat`
