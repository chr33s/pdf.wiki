[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / HmacRIPEMD160

# Variable: HmacRIPEMD160()

> `const` **HmacRIPEMD160**: (`message`, `key`) => [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [ripemd160.ts:230](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/ripemd160.ts#L230)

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
const hmac = HmacRIPEMD160(message, key);
```
