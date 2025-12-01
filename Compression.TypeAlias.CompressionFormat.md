[@chr33s/pdf](../wiki/Home) / [@chr33s/compression](../wiki/Compression) / CompressionFormat

# Type Alias: CompressionFormat

> **CompressionFormat** = `"deflate"` \| `"deflate-raw"` \| `"gzip"`

Defined in: [index.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/compression/src/index.ts#L9)

Compression utilities using web CompressionStream and DecompressionStream APIs.
Provides both deflate (compression) and inflate (decompression) functions.

Note: These APIs work with zlib-wrapped deflate format by default.
For raw deflate (no zlib header), use the 'deflate-raw' format.
