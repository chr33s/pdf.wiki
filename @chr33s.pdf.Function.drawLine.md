[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / drawLine

# Function: drawLine()

> **drawLine**(`options`): [`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]

Defined in: [packages/pdf/src/api/operations.ts:189](https://github.com/chr33s/pdf/blob/e05eec3f36ef4e4a3a7ed7b3fa43d84b90a79482/packages/pdf/src/api/operations.ts#L189)

## Parameters

### options

#### clipSpaces?

[`Space`](../wiki/@chr33s.pdf.TypeAlias.Space)[]

#### color

[`Color`](../wiki/@chr33s.pdf.TypeAlias.Color) \| `undefined`

#### dashArray?

(`number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber))[]

#### dashPhase?

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber)

#### end

\{ `x`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber); `y`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber); \}

#### end.x

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber)

#### end.y

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber)

#### graphicsState?

`string` \| [`PDFName`](../wiki/@chr33s.pdf.Class.PDFName)

#### lineCap?

[`LineCapStyle`](../wiki/@chr33s.pdf.TypeAlias.LineCapStyle)

#### matrix?

[`TransformationMatrix`](../wiki/@chr33s.pdf.TypeAlias.TransformationMatrix)

#### start

\{ `x`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber); `y`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber); \}

#### start.x

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber)

#### start.y

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber)

#### thickness

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf.Class.PDFNumber)

## Returns

[`PDFOperator`](../wiki/@chr33s.pdf.Class.PDFOperator)[]
