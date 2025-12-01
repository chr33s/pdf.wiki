[@chr33s/pdf](../wiki/Home) / [@chr33s/compression](../wiki/@chr33s.compression) / CompressionFormat

# Type Alias: CompressionFormat

> **CompressionFormat** = `"deflate"` \| `"deflate-raw"` \| `"gzip"`

Defined in: [index.ts:9](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/compression/src/index.ts#L9)

Compression utilities using web CompressionStream and DecompressionStream APIs.
Provides both deflate (compression) and inflate (decompression) functions.

Note: These APIs work with zlib-wrapped deflate format by default.
For raw deflate (no zlib header), use the 'deflate-raw' format.
