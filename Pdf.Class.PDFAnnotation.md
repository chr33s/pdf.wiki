[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFAnnotation

# Class: PDFAnnotation

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L8)

## Extended by

- [`PDFWidgetAnnotation`](../wiki/Pdf.Class.PDFWidgetAnnotation)

## Constructors

### Constructor

> `protected` **new PDFAnnotation**(`dict`): `PDFAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L13)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`PDFAnnotation`

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L9)

## Methods

### AP()

> **AP**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L22)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

***

### clearFlag()

> **clearFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:137](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L137)

#### Parameters

##### flag

`number`

#### Returns

`void`

***

### ensureAP()

> **ensureAP**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L56)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

***

### F()

> **F**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:26](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L26)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

***

### getAppearances()

> **getAppearances**(): \{ `down?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `normal`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `rollover?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); \} \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:101](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L101)

#### Returns

\{ `down?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `normal`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `rollover?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); \} \| `undefined`

***

### getAppearanceState()

> **getAppearanceState**(): [`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L42)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:119](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L119)

#### Returns

`number`

***

### getNormalAppearance()

> **getNormalAppearance**(): [`PDFRef`](../wiki/Pdf.Class.PDFRef) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L65)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

***

### getRectangle()

> **getRectangle**(): `object`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:31](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L31)

#### Returns

`object`

##### height

> **height**: `number`

##### width

> **width**: `number`

##### x

> **x**: `number`

##### y

> **y**: `number`

***

### hasFlag()

> **hasFlag**(`flag`): `boolean`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:127](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L127)

#### Parameters

##### flag

`number`

#### Returns

`boolean`

***

### Rect()

> **Rect**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:18](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L18)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

***

### removeDownAppearance()

> **removeDownAppearance**(): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:96](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L96)

#### Returns

`void`

***

### removeRolloverAppearance()

> **removeRolloverAppearance**(): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:91](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L91)

#### Returns

`void`

***

### setAppearances()

> **setAppearances**(`appearances`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L52)

#### Parameters

##### appearances

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`void`

***

### setAppearanceState()

> **setAppearanceState**(`state`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:48](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L48)

#### Parameters

##### state

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Returns

`void`

***

### setDownAppearance()

> **setDownAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L86)

#### Parameters

##### appearance

A PDFDict or PDFStream (direct or ref)

[`PDFRef`](../wiki/Pdf.Class.PDFRef) | [`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`void`

***

### setFlag()

> **setFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:132](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L132)

#### Parameters

##### flag

`number`

#### Returns

`void`

***

### setFlags()

> **setFlags**(`flags`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:123](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L123)

#### Parameters

##### flags

`number`

#### Returns

`void`

***

### setFlagTo()

> **setFlagTo**(`flag`, `enable`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:142](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L142)

#### Parameters

##### flag

`number`

##### enable

`boolean`

#### Returns

`void`

***

### setNormalAppearance()

> **setNormalAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:74](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L74)

#### Parameters

##### appearance

A PDFDict or PDFStream (direct or ref)

[`PDFRef`](../wiki/Pdf.Class.PDFRef) | [`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`void`

***

### setRectangle()

> **setRectangle**(`rect`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:36](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L36)

#### Parameters

##### rect

###### height

`number`

###### width

`number`

###### x

`number`

###### y

`number`

#### Returns

`void`

***

### setRolloverAppearance()

> **setRolloverAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L80)

#### Parameters

##### appearance

A PDFDict or PDFStream (direct or ref)

[`PDFRef`](../wiki/Pdf.Class.PDFRef) | [`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`void`

***

### fromDict()

> `static` **fromDict**(`dict`): `PDFAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L11)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`PDFAnnotation`
