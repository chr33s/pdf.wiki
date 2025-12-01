[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / ripemd160

# Function: ripemd160()

> **ripemd160**(`message`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [ripemd160.ts:215](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L215)

Shortcut function to the hasher's object interface.

## Parameters

### message

The message to hash.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

## Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The hash.

## Example

```ts
const hash = ripemd160('message');
    const hash = ripemd160(wordArray);
```
