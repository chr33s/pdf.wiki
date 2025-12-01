[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / Comment

# Class: Comment

Defined in: [nodes.ts:71](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L71)

Represents a comment

## Extends

- [`Node`](../wiki/Dfa.Class.Node)

## Constructors

### Constructor

> **new Comment**(`value`): `Comment`

Defined in: [nodes.ts:74](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L74)

#### Parameters

##### value

`string`

#### Returns

`Comment`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`constructor`](../wiki/Dfa.Class.Node#constructor)

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`followpos`](../wiki/Dfa.Class.Node#followpos)

***

### value

> `readonly` **value**: `string`

Defined in: [nodes.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L72)

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`calcFollowpos`](../wiki/Dfa.Class.Node#calcfollowpos)
