[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / Alternation

# Class: Alternation

Defined in: [nodes.ts:99](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L99)

Represents an alternation.
e.g. `a | b`

## Extends

- [`Node`](../wiki/Dfa.Class.Node)

## Constructors

### Constructor

> **new Alternation**(`a`, `b`): `Alternation`

Defined in: [nodes.ts:103](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L103)

#### Parameters

##### a

[`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

##### b

[`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

#### Returns

`Alternation`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`constructor`](../wiki/Dfa.Class.Node#constructor)

## Properties

### a

> `readonly` **a**: [`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:100](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L100)

***

### b

> `readonly` **b**: [`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:101](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L101)

***

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`followpos`](../wiki/Dfa.Class.Node#followpos)

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:113](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L113)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:117](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L117)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:109](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L109)

##### Returns

`boolean`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`calcFollowpos`](../wiki/Dfa.Class.Node#calcfollowpos)

***

### copy()

> **copy**(): `Alternation`

Defined in: [nodes.ts:121](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L121)

#### Returns

`Alternation`
