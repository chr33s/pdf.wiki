[@chr33s/pdf](../wiki/Home) / [@chr33s/dfa](../wiki/@chr33s.dfa) / Node

# Class: Node

Defined in: [nodes.ts:19](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/dfa/src/nodes.ts#L19)

Base AST node

## Extended by

- [`Variable`](../wiki/@chr33s.dfa.Class.Variable)
- [`Comment`](../wiki/@chr33s.dfa.Class.Comment)
- [`Assignment`](../wiki/@chr33s.dfa.Class.Assignment)
- [`Alternation`](../wiki/@chr33s.dfa.Class.Alternation)
- [`Concatenation`](../wiki/@chr33s.dfa.Class.Concatenation)
- [`Repeat`](../wiki/@chr33s.dfa.Class.Repeat)

## Constructors

### Constructor

> **new Node**(): `Node`

Defined in: [nodes.ts:22](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/dfa/src/nodes.ts#L22)

#### Returns

`Node`

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/dfa/src/nodes.ts#L20)

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`
