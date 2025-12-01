[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / sha3

# Function: sha3()

> **sha3**(`message`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [sha3.ts:289](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha3.ts#L289)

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
