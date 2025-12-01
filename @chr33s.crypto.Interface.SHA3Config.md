[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / SHA3Config

# Interface: SHA3Config

Defined in: [sha3.ts:72](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha3.ts#L72)

Configuration options for SHA3.

## Extends

- [`HasherConfig`](../wiki/@chr33s.crypto.Interface.HasherConfig)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### outputLength?

> `optional` **outputLength**: `number`

Defined in: [sha3.ts:78](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/sha3.ts#L78)

The desired number of bits in the output hash.
Only values permitted are: 224, 256, 384, 512.
Default: 512
