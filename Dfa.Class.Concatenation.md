[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / Concatenation

# Class: Concatenation

Defined in: [nodes.ts:130](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L130)

Represents a concatenation, or chain.
e.g. `a b c`

## Extends

- [`Node`](../wiki/Dfa.Class.Node)

## Constructors

### Constructor

> **new Concatenation**(`a`, `b`): `Concatenation`

Defined in: [nodes.ts:134](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L134)

#### Parameters

##### a

[`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

##### b

[`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

#### Returns

`Concatenation`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`constructor`](../wiki/Dfa.Class.Node#constructor)

## Properties

### a

> `readonly` **a**: [`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:131](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L131)

***

### b

> `readonly` **b**: [`ExpressionNode`](../wiki/Dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:132](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L132)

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

Defined in: [nodes.ts:144](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L144)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:153](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L153)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:140](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L140)

##### Returns

`boolean`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:162](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L162)

#### Returns

`void`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`calcFollowpos`](../wiki/Dfa.Class.Node#calcfollowpos)

***

### copy()

> **copy**(): `Concatenation`

Defined in: [nodes.ts:169](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L169)

#### Returns

`Concatenation`
