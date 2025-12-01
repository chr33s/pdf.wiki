[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/Dfa) / Node

# Class: Node

Defined in: [nodes.ts:19](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L19)

Base AST node

## Extended by

- [`Variable`](../wiki/Dfa.Class.Variable)
- [`Comment`](../wiki/Dfa.Class.Comment)
- [`Assignment`](../wiki/Dfa.Class.Assignment)
- [`Alternation`](../wiki/Dfa.Class.Alternation)
- [`Concatenation`](../wiki/Dfa.Class.Concatenation)
- [`Repeat`](../wiki/Dfa.Class.Repeat)

## Constructors

### Constructor

> **new Node**(): `Node`

Defined in: [nodes.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L22)

#### Returns

`Node`

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/Dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L20)

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`
