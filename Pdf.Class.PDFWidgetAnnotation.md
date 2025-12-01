[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFWidgetAnnotation

# Class: PDFWidgetAnnotation

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:11](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L11)

## Extends

- [`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation)

## Constructors

### Constructor

> `protected` **new PDFWidgetAnnotation**(`dict`): `PDFWidgetAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:13](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L13)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`PDFWidgetAnnotation`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`constructor`](../wiki/Pdf.Class.PDFAnnotation#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L9)

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`dict`](../wiki/Pdf.Class.PDFAnnotation#dict)

## Methods

### AP()

> **AP**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:22](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L22)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`AP`](../wiki/Pdf.Class.PDFAnnotation#ap)

***

### BS()

> **BS**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:30](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L30)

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

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`clearFlag`](../wiki/Pdf.Class.PDFAnnotation#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:36](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L36)

#### Returns

[`PDFHexString`](../wiki/Pdf.Class.PDFHexString) \| [`PDFString`](../wiki/Pdf.Class.PDFString) \| `undefined`

***

### ensureAP()

> **ensureAP**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L56)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`ensureAP`](../wiki/Pdf.Class.PDFAnnotation#ensureap)

***

### F()

> **F**(): [`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:26](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L26)

#### Returns

[`PDFNumber`](../wiki/Pdf.Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`F`](../wiki/Pdf.Class.PDFAnnotation#f)

***

### getAppearanceCharacteristics()

> **getAppearanceCharacteristics**(): [`AppearanceCharacteristics`](../wiki/Pdf.Class.AppearanceCharacteristics) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:66](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L66)

#### Returns

[`AppearanceCharacteristics`](../wiki/Pdf.Class.AppearanceCharacteristics) \| `undefined`

***

### getAppearances()

> **getAppearances**(): \{ `down?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `normal`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `rollover?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); \} \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:101](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L101)

#### Returns

\{ `down?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `normal`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); `rollover?`: [`PDFStream`](../wiki/Pdf.Class.PDFStream) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict); \} \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`getAppearances`](../wiki/Pdf.Class.PDFAnnotation#getappearances)

***

### getAppearanceState()

> **getAppearanceState**(): [`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L42)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`getAppearanceState`](../wiki/Pdf.Class.PDFAnnotation#getappearancestate)

***

### getBorderStyle()

> **getBorderStyle**(): `BorderStyle` \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:81](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L81)

#### Returns

`BorderStyle` \| `undefined`

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:56](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L56)

#### Returns

`string` \| `undefined`

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:119](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L119)

#### Returns

`number`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`getFlags`](../wiki/Pdf.Class.PDFAnnotation#getflags)

***

### getNormalAppearance()

> **getNormalAppearance**(): [`PDFRef`](../wiki/Pdf.Class.PDFRef) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:65](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L65)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef) \| [`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`getNormalAppearance`](../wiki/Pdf.Class.PDFAnnotation#getnormalappearance)

***

### getOnValue()

> **getOnValue**(): [`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:96](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L96)

#### Returns

[`PDFName`](../wiki/Pdf.Class.PDFName) \| `undefined`

***

### getOrCreateAppearanceCharacteristics()

> **getOrCreateAppearanceCharacteristics**(): [`AppearanceCharacteristics`](../wiki/Pdf.Class.AppearanceCharacteristics)

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L72)

#### Returns

[`AppearanceCharacteristics`](../wiki/Pdf.Class.AppearanceCharacteristics)

***

### getOrCreateBorderStyle()

> **getOrCreateBorderStyle**(): `BorderStyle`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:87](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L87)

#### Returns

`BorderStyle`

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

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`getRectangle`](../wiki/Pdf.Class.PDFAnnotation#getrectangle)

***

### hasFlag()

> **hasFlag**(`flag`): `boolean`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:127](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L127)

#### Parameters

##### flag

`number`

#### Returns

`boolean`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`hasFlag`](../wiki/Pdf.Class.PDFAnnotation#hasflag)

***

### MK()

> **MK**(): [`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:24](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L24)

#### Returns

[`PDFDict`](../wiki/Pdf.Class.PDFDict) \| `undefined`

***

### P()

> **P**(): [`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:42](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L42)

#### Returns

[`PDFRef`](../wiki/Pdf.Class.PDFRef) \| `undefined`

***

### Rect()

> **Rect**(): [`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:18](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L18)

#### Returns

[`PDFArray`](../wiki/Pdf.Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`Rect`](../wiki/Pdf.Class.PDFAnnotation#rect)

***

### removeDownAppearance()

> **removeDownAppearance**(): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:96](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L96)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`removeDownAppearance`](../wiki/Pdf.Class.PDFAnnotation#removedownappearance)

***

### removeRolloverAppearance()

> **removeRolloverAppearance**(): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:91](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L91)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`removeRolloverAppearance`](../wiki/Pdf.Class.PDFAnnotation#removerolloverappearance)

***

### setAppearances()

> **setAppearances**(`appearances`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L52)

#### Parameters

##### appearances

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setAppearances`](../wiki/Pdf.Class.PDFAnnotation#setappearances)

***

### setAppearanceState()

> **setAppearanceState**(`state`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:48](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L48)

#### Parameters

##### state

[`PDFName`](../wiki/Pdf.Class.PDFName)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setAppearanceState`](../wiki/Pdf.Class.PDFAnnotation#setappearancestate)

***

### setDefaultAppearance()

> **setDefaultAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:52](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L52)

#### Parameters

##### appearance

`string`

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

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setDownAppearance`](../wiki/Pdf.Class.PDFAnnotation#setdownappearance)

***

### setFlag()

> **setFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:132](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L132)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setFlag`](../wiki/Pdf.Class.PDFAnnotation#setflag)

***

### setFlags()

> **setFlags**(`flags`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:123](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-annotation.ts#L123)

#### Parameters

##### flags

`number`

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setFlags`](../wiki/Pdf.Class.PDFAnnotation#setflags)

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

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setFlagTo`](../wiki/Pdf.Class.PDFAnnotation#setflagto)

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

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setNormalAppearance`](../wiki/Pdf.Class.PDFAnnotation#setnormalappearance)

***

### setP()

> **setP**(`page`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:48](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L48)

#### Parameters

##### page

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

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

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setRectangle`](../wiki/Pdf.Class.PDFAnnotation#setrectangle)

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

#### Inherited from

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`setRolloverAppearance`](../wiki/Pdf.Class.PDFAnnotation#setrolloverappearance)

***

### create()

> `static` **create**(`context`, `parent`): `PDFWidgetAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:14](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L14)

#### Parameters

##### context

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### parent

[`PDFRef`](../wiki/Pdf.Class.PDFRef)

#### Returns

`PDFWidgetAnnotation`

***

### fromDict()

> `static` **fromDict**(`dict`): `PDFWidgetAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L12)

#### Parameters

##### dict

[`PDFDict`](../wiki/Pdf.Class.PDFDict)

#### Returns

`PDFWidgetAnnotation`

#### Overrides

[`PDFAnnotation`](../wiki/Pdf.Class.PDFAnnotation).[`fromDict`](../wiki/Pdf.Class.PDFAnnotation#fromdict)
