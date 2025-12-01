[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / Assignment

# Class: Assignment

Defined in: [nodes.ts:84](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L84)

Represents an assignment statement.
e.g. `variable = expression;`

## Extends

- [`Node`](../wiki/Dfa.Class.Node)

## Constructors

### Constructor

> **new Assignment**(`variable`, `expression`): `Assignment`

Defined in: [nodes.ts:88](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L88)

#### Parameters

##### variable

[`Variable`](../wiki/Dfa.Class.Variable)

##### expression

[`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

#### Returns

`Assignment`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`constructor`](../wiki/Dfa.Class.Node#constructor)

## Properties

### expression

> **expression**: [`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L86)

***

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`followpos`](../wiki/Dfa.Class.Node#followpos)

***

### variable

> `readonly` **variable**: [`Variable`](../wiki/Dfa.Class.Variable)

Defined in: [nodes.ts:85](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L85)

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`calcFollowpos`](../wiki/Dfa.Class.Node#calcfollowpos)
