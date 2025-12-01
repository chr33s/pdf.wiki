[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / EndMarker

# Class: EndMarker

Defined in: [nodes.ts:287](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L287)

Marks the end of an expression

## Extends

- `Leaf`

## Constructors

### Constructor

> **new EndMarker**(): `EndMarker`

Defined in: [nodes.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L22)

#### Returns

`EndMarker`

#### Inherited from

`Leaf.constructor`

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L20)

#### Inherited from

`Leaf.followpos`

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:259](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L259)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

#### Inherited from

`Leaf.firstpos`

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:263](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L263)

##### Returns

`Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

#### Inherited from

`Leaf.lastpos`

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:255](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L255)

##### Returns

`boolean`

#### Inherited from

`Leaf.nullable`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

`Leaf.calcFollowpos`

***

### copy()

> **copy**(): `this`

Defined in: [nodes.ts:251](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L251)

#### Returns

`this`

#### Inherited from

`Leaf.copy`
