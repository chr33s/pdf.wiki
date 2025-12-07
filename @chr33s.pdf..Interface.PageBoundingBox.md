[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PageBoundingBox

# Interface: PageBoundingBox

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:30](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L30)

Represents a page bounding box.
Usually `left` and `bottom` are 0 and right, top are equal
to width, height if you want to clip to the whole page.

      y
      ^
      | +--------+ (width,height)
      | |        |
      | |  Page  |
      | |        |
      | |        |
(0,0) | +--------+
      +----------> x

## Properties

### bottom

> **bottom**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:32](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L32)

***

### left

> **left**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:31](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L31)

***

### right

> **right**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:33](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L33)

***

### top

> **top**: `number`

Defined in: [packages/pdf/src/core/embedders/pdf-page-embedder.ts:34](https://github.com/chr33s/pdf/blob/c4bf5b65e2b994b2c509c842f82f3faf7f679f1e/packages/pdf/src/core/embedders/pdf-page-embedder.ts#L34)
