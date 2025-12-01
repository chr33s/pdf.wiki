[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / ripemd160

# Function: ripemd160()

> **ripemd160**(`message`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [ripemd160.ts:215](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/ripemd160.ts#L215)

Shortcut function to the hasher's object interface.

## Parameters

### message

The message to hash.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

## Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The hash.

## Example

```ts
const hash = ripemd160('message');
    const hash = ripemd160(wordArray);
```
