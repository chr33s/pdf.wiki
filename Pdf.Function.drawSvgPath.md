[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / drawSvgPath

# Function: drawSvgPath()

> **drawSvgPath**(`path`, `options`): [`PDFOperator`](../wiki/Pdf.Class.PDFOperator)[]

Defined in: [packages/pdf/src/api/operations.ts:353](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/operations.ts#L353)

## Parameters

### path

`string`

### options

#### borderColor

[`Color`](../wiki/Pdf.TypeAlias.Color) \| `undefined`

#### borderDashArray?

(`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber))[]

#### borderDashPhase?

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### borderLineCap?

[`LineCapStyle`](../wiki/Pdf.TypeAlias.LineCapStyle)

#### borderWidth

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### clipSpaces?

[`Space`](../wiki/Pdf.TypeAlias.Space)[]

#### color

[`Color`](../wiki/Pdf.TypeAlias.Color) \| `undefined`

#### fillRule?

[`FillRule`](../wiki/Pdf.TypeAlias.FillRule)

#### graphicsState?

`string` \| [`PDFName`](../wiki/Pdf.Class.PDFName)

#### matrix?

[`TransformationMatrix`](../wiki/Pdf.TypeAlias.TransformationMatrix)

#### rotate?

[`Rotation`](../wiki/Pdf.TypeAlias.Rotation)

#### scale

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### x

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

#### y

`number` \| [`PDFNumber`](../wiki/Pdf.Class.PDFNumber)

## Returns

[`PDFOperator`](../wiki/Pdf.Class.PDFOperator)[]
