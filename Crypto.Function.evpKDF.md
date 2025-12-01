[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / evpKDF

# Function: evpKDF()

> **evpKDF**(`password`, `salt`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [evpkdf.ts:105](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/evpkdf.ts#L105)

Derives a key from a password.

## Parameters

### password

The password.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

### salt

A salt.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

### cfg?

[`EvpKDFConfig`](../wiki/Crypto.Interface.EvpKDFConfig)

Configuration options.

## Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The derived key.
