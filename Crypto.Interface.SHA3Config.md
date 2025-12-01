[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / SHA3Config

# Interface: SHA3Config

Defined in: [sha3.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha3.ts#L72)

Configuration options for SHA3.

## Extends

- [`HasherConfig`](../wiki/Crypto.Interface.HasherConfig)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### outputLength?

> `optional` **outputLength**: `number`

Defined in: [sha3.ts:78](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/sha3.ts#L78)

The desired number of bits in the output hash.
Only values permitted are: 224, 256, 384, 512.
Default: 512
