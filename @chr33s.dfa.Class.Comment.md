[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/@chr33s.dfa) / Comment

# Class: Comment

Defined in: [nodes.ts:71](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/dfa/src/nodes.ts#L71)

Represents a comment

## Extends

- [`Node`](../wiki/@chr33s.dfa.Class.Node)

## Constructors

### Constructor

> **new Comment**(`value`): `Comment`

Defined in: [nodes.ts:74](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/dfa/src/nodes.ts#L74)

#### Parameters

##### value

`string`

#### Returns

`Comment`

#### Overrides

[`Node`](../wiki/@chr33s.dfa.Class.Node).[`constructor`](../wiki/@chr33s.dfa.Class.Node#constructor)

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/@chr33s.dfa.Class.Node).[`followpos`](../wiki/@chr33s.dfa.Class.Node#followpos)

***

### value

> `readonly` **value**: `string`

Defined in: [nodes.ts:72](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/dfa/src/nodes.ts#L72)

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

[`Node`](../wiki/@chr33s.dfa.Class.Node).[`calcFollowpos`](../wiki/@chr33s.dfa.Class.Node#calcfollowpos)
