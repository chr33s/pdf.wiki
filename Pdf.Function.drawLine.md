[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / drawLine

# Function: drawLine()

> **drawLine**(`options`): [`PDFOperator`](../wiki/Pdf.Class.PDFOperator)[]

Defined in: [packages/pdf/src/api/operations.ts:189](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/operations.ts#L189)

## Parameters

### options

#### clipSpaces?

[`Space`](../wiki/Pdf.TypeAlias.Space)[]

#### color

[`Color`](../wiki/Pdf.TypeAlias.Color) \| `undefined`

#### dashArray?

(`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber))[]

#### dashPhase?

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### end

\{ `x`: `number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber); `y`: `number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber); \}

#### end.x

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### end.y

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### graphicsState?

`string` \| [`PDFName`](../wiki/Pdf.Class.PDFName)

#### lineCap?

[`LineCapStyle`](../wiki/Pdf.TypeAlias.LineCapStyle)

#### matrix?

[`TransformationMatrix`](../wiki/Pdf.TypeAlias.TransformationMatrix)

#### start

\{ `x`: `number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber); `y`: `number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber); \}

#### start.x

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### start.y

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### thickness

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

## Returns

[`PDFOperator`](../wiki/Pdf.Class.PDFOperator)[]
