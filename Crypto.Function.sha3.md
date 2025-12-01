[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / sha3

# Function: sha3()

> **sha3**(`message`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [sha3.ts:289](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha3.ts#L289)

Shortcut function to the hasher's object interface.

## Parameters

### message

The message to hash.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

### cfg?

[`SHA3Config`](../wiki/Crypto.Interface.SHA3Config)

Configuration options.

## Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The hash.

## Example

```ts
const hash = sha3('message');
    const hash = sha3(wordArray);
    const hash = sha3('message', { outputLength: 256 });
```
