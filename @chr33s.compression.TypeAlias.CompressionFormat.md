[@chr33s/pdf](../wiki/Home) / [@chr33s/compression](../wiki/@chr33s.compression) / CompressionFormat

# Type Alias: CompressionFormat

> **CompressionFormat** = `"deflate"` \| `"deflate-raw"` \| `"gzip"`

Defined in: [index.ts:9](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/compression/src/index.ts#L9)

Compression utilities using web CompressionStream and DecompressionStream APIs.
Provides both deflate (compression) and inflate (decompression) functions.

Note: These APIs work with zlib-wrapped deflate format by default.
For raw deflate (no zlib header), use the 'deflate-raw' format.
