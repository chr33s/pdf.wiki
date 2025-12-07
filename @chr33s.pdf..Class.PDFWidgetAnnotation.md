[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFWidgetAnnotation

# Class: PDFWidgetAnnotation

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:11](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L11)

## Extends

- [`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation)

## Constructors

### Constructor

> `protected` **new PDFWidgetAnnotation**(`dict`): `PDFWidgetAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:13](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L13)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`PDFWidgetAnnotation`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`constructor`](../wiki/@chr33s.pdf..Class.PDFAnnotation#constructor)

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:9](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L9)

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`dict`](../wiki/@chr33s.pdf..Class.PDFAnnotation#dict)

## Methods

### AP()

> **AP**(): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:22](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L22)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`AP`](../wiki/@chr33s.pdf..Class.PDFAnnotation#ap)

***

### BS()

> **BS**(): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:30](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L30)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

***

### clearFlag()

> **clearFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:134](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L134)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`clearFlag`](../wiki/@chr33s.pdf..Class.PDFAnnotation#clearflag)

***

### DA()

> **DA**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:36](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L36)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

***

### ensureAP()

> **ensureAP**(): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:56](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L56)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`ensureAP`](../wiki/@chr33s.pdf..Class.PDFAnnotation#ensureap)

***

### F()

> **F**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:26](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L26)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`F`](../wiki/@chr33s.pdf..Class.PDFAnnotation#f)

***

### getAppearanceCharacteristics()

> **getAppearanceCharacteristics**(): [`AppearanceCharacteristics`](../wiki/@chr33s.pdf..Class.AppearanceCharacteristics) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:66](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L66)

#### Returns

[`AppearanceCharacteristics`](../wiki/@chr33s.pdf..Class.AppearanceCharacteristics) \| `undefined`

***

### getAppearances()

> **getAppearances**(): \{ `down?`: [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict); `normal`: [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict); `rollover?`: [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict); \} \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:98](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L98)

#### Returns

\{ `down?`: [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict); `normal`: [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict); `rollover?`: [`PDFStream`](../wiki/@chr33s.pdf..Class.PDFStream) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict); \} \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`getAppearances`](../wiki/@chr33s.pdf..Class.PDFAnnotation#getappearances)

***

### getAppearanceState()

> **getAppearanceState**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:42](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L42)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`getAppearanceState`](../wiki/@chr33s.pdf..Class.PDFAnnotation#getappearancestate)

***

### getBorderStyle()

> **getBorderStyle**(): `BorderStyle` \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:81](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L81)

#### Returns

`BorderStyle` \| `undefined`

***

### getDefaultAppearance()

> **getDefaultAppearance**(): `string` \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:56](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L56)

#### Returns

`string` \| `undefined`

***

### getFlags()

> **getFlags**(): `number`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:116](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L116)

#### Returns

`number`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`getFlags`](../wiki/@chr33s.pdf..Class.PDFAnnotation#getflags)

***

### getNormalAppearance()

> **getNormalAppearance**(): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:65](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L65)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`getNormalAppearance`](../wiki/@chr33s.pdf..Class.PDFAnnotation#getnormalappearance)

***

### getOnValue()

> **getOnValue**(): [`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:96](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L96)

#### Returns

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName) \| `undefined`

***

### getOrCreateAppearanceCharacteristics()

> **getOrCreateAppearanceCharacteristics**(): [`AppearanceCharacteristics`](../wiki/@chr33s.pdf..Class.AppearanceCharacteristics)

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:72](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L72)

#### Returns

[`AppearanceCharacteristics`](../wiki/@chr33s.pdf..Class.AppearanceCharacteristics)

***

### getOrCreateBorderStyle()

> **getOrCreateBorderStyle**(): `BorderStyle`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:87](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L87)

#### Returns

`BorderStyle`

***

### getRectangle()

> **getRectangle**(): `object`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:31](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L31)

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

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`getRectangle`](../wiki/@chr33s.pdf..Class.PDFAnnotation#getrectangle)

***

### hasFlag()

> **hasFlag**(`flag`): `boolean`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:124](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L124)

#### Parameters

##### flag

`number`

#### Returns

`boolean`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`hasFlag`](../wiki/@chr33s.pdf..Class.PDFAnnotation#hasflag)

***

### MK()

> **MK**(): [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:24](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L24)

#### Returns

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict) \| `undefined`

***

### P()

> **P**(): [`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:42](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L42)

#### Returns

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) \| `undefined`

***

### Rect()

> **Rect**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:18](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L18)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`Rect`](../wiki/@chr33s.pdf..Class.PDFAnnotation#rect)

***

### removeDownAppearance()

> **removeDownAppearance**(): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:93](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L93)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`removeDownAppearance`](../wiki/@chr33s.pdf..Class.PDFAnnotation#removedownappearance)

***

### removeRolloverAppearance()

> **removeRolloverAppearance**(): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:88](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L88)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`removeRolloverAppearance`](../wiki/@chr33s.pdf..Class.PDFAnnotation#removerolloverappearance)

***

### setAppearances()

> **setAppearances**(`appearances`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:52](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L52)

#### Parameters

##### appearances

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setAppearances`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setappearances)

***

### setAppearanceState()

> **setAppearanceState**(`state`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:48](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L48)

#### Parameters

##### state

[`PDFName`](../wiki/@chr33s.pdf..Class.PDFName)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setAppearanceState`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setappearancestate)

***

### setDefaultAppearance()

> **setDefaultAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:52](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L52)

#### Parameters

##### appearance

`string`

#### Returns

`void`

***

### setDownAppearance()

> **setDownAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:83](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L83)

#### Parameters

##### appearance

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) | [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setDownAppearance`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setdownappearance)

***

### setFlag()

> **setFlag**(`flag`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:129](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L129)

#### Parameters

##### flag

`number`

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setFlag`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setflag)

***

### setFlags()

> **setFlags**(`flags`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:120](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L120)

#### Parameters

##### flags

`number`

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setFlags`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setflags)

***

### setFlagTo()

> **setFlagTo**(`flag`, `enable`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:139](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L139)

#### Parameters

##### flag

`number`

##### enable

`boolean`

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setFlagTo`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setflagto)

***

### setNormalAppearance()

> **setNormalAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:73](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L73)

#### Parameters

##### appearance

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) | [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setNormalAppearance`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setnormalappearance)

***

### setP()

> **setP**(`page`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:48](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L48)

#### Parameters

##### page

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`void`

***

### setRectangle()

> **setRectangle**(`rect`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:36](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L36)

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

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setRectangle`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setrectangle)

***

### setRolloverAppearance()

> **setRolloverAppearance**(`appearance`): `void`

Defined in: [packages/pdf/src/core/annotation/pdf-annotation.ts:78](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-annotation.ts#L78)

#### Parameters

##### appearance

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef) | [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`void`

#### Inherited from

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`setRolloverAppearance`](../wiki/@chr33s.pdf..Class.PDFAnnotation#setrolloverappearance)

***

### create()

> `static` **create**(`context`, `parent`): `PDFWidgetAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:14](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L14)

#### Parameters

##### context

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### parent

[`PDFRef`](../wiki/@chr33s.pdf..Class.PDFRef)

#### Returns

`PDFWidgetAnnotation`

***

### fromDict()

> `static` **fromDict**(`dict`): `PDFWidgetAnnotation`

Defined in: [packages/pdf/src/core/annotation/pdf-widget-annotation.ts:12](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/annotation/pdf-widget-annotation.ts#L12)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`PDFWidgetAnnotation`

#### Overrides

[`PDFAnnotation`](../wiki/@chr33s.pdf..Class.PDFAnnotation).[`fromDict`](../wiki/@chr33s.pdf..Class.PDFAnnotation#fromdict)
