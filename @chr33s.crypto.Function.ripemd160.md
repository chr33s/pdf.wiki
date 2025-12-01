[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / ripemd160

# Function: ripemd160()

> **ripemd160**(`message`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [ripemd160.ts:215](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/ripemd160.ts#L215)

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
