[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-dfa](../wiki/@chr33s.pdf-dfa) / Assignment

# Class: Assignment

Defined in: [nodes.ts:84](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L84)

Represents an assignment statement.
e.g. `variable = expression;`

## Extends

- [`Node`](../wiki/@chr33s.pdf-dfa.Class.Node)

## Constructors

### Constructor

> **new Assignment**(`variable`, `expression`): `Assignment`

Defined in: [nodes.ts:88](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L88)

#### Parameters

##### variable

[`Variable`](../wiki/@chr33s.pdf-dfa.Class.Variable)

##### expression

[`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

#### Returns

`Assignment`

#### Overrides

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`constructor`](../wiki/@chr33s.pdf-dfa.Class.Node#constructor)

## Properties

### expression

> **expression**: [`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:86](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L86)

***

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`followpos`](../wiki/@chr33s.pdf-dfa.Class.Node#followpos)

***

### variable

> `readonly` **variable**: [`Variable`](../wiki/@chr33s.pdf-dfa.Class.Variable)

Defined in: [nodes.ts:85](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L85)

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`calcFollowpos`](../wiki/@chr33s.pdf-dfa.Class.Node#calcfollowpos)
