[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / HmacSHA3

# Variable: HmacSHA3()

> `const` **HmacSHA3**: (`message`, `key`) => [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [sha3.ts:304](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/sha3.ts#L304)

Shortcut function to the HMAC's object interface.

## Parameters

### message

The message to hash.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### key

The secret key.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

## Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The HMAC.

## Example

```ts
const hmac = HmacSHA3(message, key);
```
