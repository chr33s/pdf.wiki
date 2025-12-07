[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-dfa](../wiki/@chr33s.pdf-dfa) / StateMachine

# Class: StateMachine

Defined in: [state-machine.ts:16](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/state-machine.ts#L16)

A StateMachine represents a deterministic finite automaton.
It can perform matches over a sequence of values, similar to a regular expression.

## Constructors

### Constructor

> **new StateMachine**(`dfa`): `StateMachine`

Defined in: [state-machine.ts:21](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/state-machine.ts#L21)

#### Parameters

##### dfa

[`StateMachineConfig`](../wiki/@chr33s.pdf-dfa.Interface.StateMachineConfig)

#### Returns

`StateMachine`

## Properties

### accepting

> `readonly` **accepting**: `boolean`[]

Defined in: [state-machine.ts:18](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/state-machine.ts#L18)

***

### stateTable

> `readonly` **stateTable**: `number`[][]

Defined in: [state-machine.ts:17](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/state-machine.ts#L17)

***

### tags

> `readonly` **tags**: `string`[][]

Defined in: [state-machine.ts:19](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/state-machine.ts#L19)

## Methods

### apply()

> **apply**(`input`, `actions`): `void`

Defined in: [state-machine.ts:81](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/state-machine.ts#L81)

For each match over the input sequence, action functions matching
the tag definitions in the input pattern are called with the startIndex,
endIndex, and sub-match sequence.

#### Parameters

##### input

readonly `number`[]

##### actions

`Record`\<`string`, (`start`, `end`, `slice`) => `void`\>

#### Returns

`void`

***

### match()

> **match**(`input`): `Iterable`\<[`Match`](../wiki/@chr33s.pdf-dfa.TypeAlias.Match)\>

Defined in: [state-machine.ts:31](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/dfa/src/state-machine.ts#L31)

Returns an iterable object that yields pattern matches over the input sequence.
Matches are of the form [startIndex, endIndex, tags].

#### Parameters

##### input

readonly `number`[]

#### Returns

`Iterable`\<[`Match`](../wiki/@chr33s.pdf-dfa.TypeAlias.Match)\>
