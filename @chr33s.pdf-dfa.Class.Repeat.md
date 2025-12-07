[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-dfa](../wiki/@chr33s.pdf-dfa) / Repeat

# Class: Repeat

Defined in: [nodes.ts:178](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L178)

Represents a repetition.
e.g. `a+`, `b*`, or `c?`

## Extends

- [`Node`](../wiki/@chr33s.pdf-dfa.Class.Node)

## Constructors

### Constructor

> **new Repeat**(`expression`, `op`): `Repeat`

Defined in: [nodes.ts:182](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L182)

#### Parameters

##### expression

[`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

##### op

[`RepeatOperator`](../wiki/@chr33s.pdf-dfa.TypeAlias.RepeatOperator)

#### Returns

`Repeat`

#### Overrides

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`constructor`](../wiki/@chr33s.pdf-dfa.Class.Node#constructor)

## Properties

### expression

> `readonly` **expression**: [`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:179](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L179)

***

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`followpos`](../wiki/@chr33s.pdf-dfa.Class.Node#followpos)

***

### op

> `readonly` **op**: [`RepeatOperator`](../wiki/@chr33s.pdf-dfa.TypeAlias.RepeatOperator)

Defined in: [nodes.ts:180](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L180)

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:192](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L192)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:196](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L196)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:188](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L188)

##### Returns

`boolean`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:200](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L200)

#### Returns

`void`

#### Overrides

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`calcFollowpos`](../wiki/@chr33s.pdf-dfa.Class.Node#calcfollowpos)

***

### copy()

> **copy**(): `Repeat`

Defined in: [nodes.ts:209](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/dfa/src/nodes.ts#L209)

#### Returns

`Repeat`
