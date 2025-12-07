[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-dfa](../wiki/@chr33s.pdf-dfa) / Tag

# Class: Tag

Defined in: [nodes.ts:293](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L293)

Represents a tag
e.g. `a:(a b)`

## Extends

- `Leaf`

## Constructors

### Constructor

> **new Tag**(`name`): `Tag`

Defined in: [nodes.ts:296](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L296)

#### Parameters

##### name

`string`

#### Returns

`Tag`

#### Overrides

`Leaf.constructor`

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L20)

#### Inherited from

`Leaf.followpos`

***

### name

> `readonly` **name**: `string`

Defined in: [nodes.ts:294](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L294)

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:259](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L259)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

#### Inherited from

`Leaf.firstpos`

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:263](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L263)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

#### Inherited from

`Leaf.lastpos`

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:301](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L301)

##### Returns

`boolean`

#### Overrides

`Leaf.nullable`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

`Leaf.calcFollowpos`

***

### copy()

> **copy**(): `this`

Defined in: [nodes.ts:305](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/dfa/src/nodes.ts#L305)

#### Returns

`this`

#### Overrides

`Leaf.copy`
