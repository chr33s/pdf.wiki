[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-dfa](../wiki/@chr33s.pdf-dfa) / Literal

# Class: Literal

Defined in: [nodes.ts:271](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L271)

Represents a literal value, e.g. a number

## Extends

- `Leaf`

## Constructors

### Constructor

> **new Literal**(`value`): `Literal`

Defined in: [nodes.ts:274](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L274)

#### Parameters

##### value

`number`

#### Returns

`Literal`

#### Overrides

`Leaf.constructor`

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L20)

#### Inherited from

`Leaf.followpos`

***

### value

> `readonly` **value**: `number`

Defined in: [nodes.ts:272](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L272)

## Accessors

### firstpos

#### Get Signature

> **get** **firstpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:259](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L259)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

#### Inherited from

`Leaf.firstpos`

***

### lastpos

#### Get Signature

> **get** **lastpos**(): `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:263](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L263)

##### Returns

`Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

#### Inherited from

`Leaf.lastpos`

***

### nullable

#### Get Signature

> **get** **nullable**(): `boolean`

Defined in: [nodes.ts:255](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L255)

##### Returns

`boolean`

#### Inherited from

`Leaf.nullable`

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`

#### Inherited from

`Leaf.calcFollowpos`

***

### copy()

> **copy**(): `this`

Defined in: [nodes.ts:279](https://github.com/chr33s/pdf/blob/a3f95d1bde2645488e18a7908ba2f5cf8837dd25/packages/dfa/src/nodes.ts#L279)

#### Returns

`this`

#### Overrides

`Leaf.copy`
