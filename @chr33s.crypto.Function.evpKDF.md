[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / evpKDF

# Function: evpKDF()

> **evpKDF**(`password`, `salt`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [evpkdf.ts:105](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/evpkdf.ts#L105)

Derives a key from a password.

## Parameters

### password

The password.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### salt

A salt.

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### cfg?

[`EvpKDFConfig`](../wiki/@chr33s.crypto.Interface.EvpKDFConfig)

Configuration options.

## Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

The derived key.
