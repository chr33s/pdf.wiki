[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / Variable

# Class: Variable

Defined in: [nodes.ts:43](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L43)

Represents a variable reference

## Extends

- [`Node`](../wiki/Dfa.Class.Node)

## Constructors

### Constructor

> **new Variable**(`name`): `Variable`

Defined in: [nodes.ts:46](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L46)

#### Parameters

##### name

`string`

#### Returns

`Variable`

#### Overrides

[`Node`](../wiki/Dfa.Class.Node).[`constructor`](../wiki/Dfa.Class.Node#constructor)

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L20)

#### Inherited from

[`Node`](../wiki/Dfa.Class.Node).[`followpos`](../wiki/Dfa.Class.Node#followpos)

***

### name

> `readonly` **name**: `string`

Defined in: [nodes.ts:44](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L44)

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:55](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L55)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:59](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L59)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:51](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L51)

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

> **copy**(): `Variable`

Defined in: [nodes.ts:63](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L63)

#### Returns

`Variable`
