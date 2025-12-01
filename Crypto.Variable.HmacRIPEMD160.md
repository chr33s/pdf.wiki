[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / HmacRIPEMD160

# Variable: HmacRIPEMD160()

> `const` **HmacRIPEMD160**: (`message`, `key`) => [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [ripemd160.ts:230](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/ripemd160.ts#L230)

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
const hmac = HmacRIPEMD160(message, key);
```
