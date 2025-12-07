[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-dfa](../wiki/@chr33s.pdf-dfa) / Node

# Class: Node

Defined in: [nodes.ts:19](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/nodes.ts#L19)

Base AST node

## Extended by

- [`Variable`](../wiki/@chr33s.pdf-dfa.Class.Variable)
- [`Comment`](../wiki/@chr33s.pdf-dfa.Class.Comment)
- [`Assignment`](../wiki/@chr33s.pdf-dfa.Class.Assignment)
- [`Alternation`](../wiki/@chr33s.pdf-dfa.Class.Alternation)
- [`Concatenation`](../wiki/@chr33s.pdf-dfa.Class.Concatenation)
- [`Repeat`](../wiki/@chr33s.pdf-dfa.Class.Repeat)

## Constructors

### Constructor

> **new Node**(): `Node`

Defined in: [nodes.ts:22](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/nodes.ts#L22)

#### Returns

`Node`

## Properties

### followpos

> `readonly` **followpos**: `Set`\<[`PositionNode`](../wiki/@chr33s.pdf-dfa.TypeAlias.PositionNode)\>

Defined in: [nodes.ts:20](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/nodes.ts#L20)

## Methods

### calcFollowpos()

> **calcFollowpos**(): `void`

Defined in: [nodes.ts:30](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/nodes.ts#L30)

#### Returns

`void`
