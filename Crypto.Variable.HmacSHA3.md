[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / HmacSHA3

# Variable: HmacSHA3()

> `const` **HmacSHA3**: (`message`, `key`) => [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [sha3.ts:304](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha3.ts#L304)

Shortcut function to the HMAC's object interface.

## Parameters

### message

The message to hash.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

### key

The secret key.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

## Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The HMAC.

## Example

```ts
const hmac = HmacSHA3(message, key);
```
