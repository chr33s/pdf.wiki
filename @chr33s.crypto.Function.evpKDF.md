[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / evpKDF

# Function: evpKDF()

> **evpKDF**(`password`, `salt`, `cfg?`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [evpkdf.ts:105](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/evpkdf.ts#L105)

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
