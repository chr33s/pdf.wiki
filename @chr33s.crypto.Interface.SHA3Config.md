[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / SHA3Config

# Interface: SHA3Config

Defined in: [sha3.ts:72](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/sha3.ts#L72)

Configuration options for SHA3.

## Extends

- [`HasherConfig`](../wiki/@chr33s.crypto.Interface.HasherConfig)

## Indexable

\[`key`: `string`\]: `unknown`

## Properties

### outputLength?

> `optional` **outputLength**: `number`

Defined in: [sha3.ts:78](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/sha3.ts#L78)

The desired number of bits in the output hash.
Only values permitted are: 224, 256, 384, 512.
Default: 512
