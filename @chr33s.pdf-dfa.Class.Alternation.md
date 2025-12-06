[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-dfa](../wiki/@chr33s.pdf-dfa) / Alternation

# Class: Alternation

Defined in: [nodes.ts:99](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L99)

Represents an alternation.
e.g. `a | b`

## Extends

- [`Node`](../wiki/@chr33s.pdf-dfa.Class.Node)

## Constructors

### Constructor

> **new Alternation**(`a`, `b`): `Alternation`

Defined in: [nodes.ts:103](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L103)

#### Parameters

##### a

[`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

##### b

[`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

#### Returns

`Alternation`

#### Overrides

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`constructor`](../wiki/@chr33s.pdf-dfa.Class.Node#constructor)

## Properties

### a

> `readonly` **a**: [`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:100](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L100)

***

### b

> `readonly` **b**: [`ExpressionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.ExpressionNode)

Defined in: [nodes.ts:101](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L101)

***

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`followpos`](../wiki/@chr33s.pdf-dfa.Class.Node#followpos)

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:113](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L113)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:117](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L117)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:109](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L109)

##### Returns

`boolean`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

[`Node`](../wiki/@chr33s.pdf-dfa.Class.Node).[`calcFollowpos`](../wiki/@chr33s.pdf-dfa.Class.Node#calcfollowpos)

***

### copy()

> **copy**(): `Alternation`

Defined in: [nodes.ts:121](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/dfa/src/nodes.ts#L121)

#### Returns

`Alternation`
