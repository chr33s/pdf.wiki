[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / drawLine

# Function: drawLine()

> **drawLine**(`options`): [`PDFOperator`](../wiki/@chr33s.pdf..Class.PDFOperator)[]

Defined in: [packages/pdf/src/api/operations.ts:191](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/api/operations.ts#L191)

## Parameters

### options

#### clipSpaces?

[`Space`](../wiki/@chr33s.pdf..TypeAlias.Space)[]

#### color

[`Color`](../wiki/@chr33s.pdf..TypeAlias.Color) \| `undefined`

#### dashArray?

(`number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber))[]

#### dashPhase?

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### end

\{ `x`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber); `y`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber); \}

#### end.x

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### end.y

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### graphicsState?

`string` \| [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### lineCap?

[`LineCapStyle`](../wiki/@chr33s.pdf..TypeAlias.LineCapStyle)

#### matrix?

[`TransformationMatrix`](../wiki/@chr33s.pdf..TypeAlias.TransformationMatrix)

#### start

\{ `x`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber); `y`: `number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber); \}

#### start.x

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### start.y

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

#### thickness

`number` \| [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber)

## Returns

[`PDFOperator`](../wiki/@chr33s.pdf..Class.PDFOperator)[]
