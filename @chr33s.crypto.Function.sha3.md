[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / sha3

# Function: sha3()

> **sha3**(`message`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [sha3.ts:289](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/sha3.ts#L289)

Shortcut function to the hasher's object interface.

## Parameters

### message

The message to hash.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### cfg?

[`SHA3Config`](../wiki/@chr33s.crypto.Interface.SHA3Config)

Configuration options.

## Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The hash.

## Example

```ts
const hash = sha3('message');
    const hash = sha3(wordArray);
    const hash = sha3('message', { outputLength: 256 });
```
