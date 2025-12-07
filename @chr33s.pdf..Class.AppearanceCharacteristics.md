[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / AppearanceCharacteristics

# Class: AppearanceCharacteristics

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:8](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L8)

## Constructors

### Constructor

> `protected` **new AppearanceCharacteristics**(`dict`): `AppearanceCharacteristics`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:14](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L14)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`AppearanceCharacteristics`

## Properties

### dict

> `readonly` **dict**: [`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:9](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L9)

## Methods

### AC()

> **AC**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:48](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L48)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

***

### BC()

> **BC**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:24](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L24)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### BG()

> **BG**(): [`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:30](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L30)

#### Returns

[`PDFArray`](../wiki/@chr33s.pdf..Class.PDFArray) \| `undefined`

***

### CA()

> **CA**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:36](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L36)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

***

### getBackgroundColor()

> **getBackgroundColor**(): `number`[] \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:72](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L72)

#### Returns

`number`[] \| `undefined`

***

### getBorderColor()

> **getBorderColor**(): `number`[] \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:58](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L58)

#### Returns

`number`[] \| `undefined`

***

### getCaptions()

> **getCaptions**(): `object`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:86](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L86)

#### Returns

`object`

##### down?

> `optional` **down**: `string`

##### normal?

> `optional` **normal**: `string`

##### rollover?

> `optional` **rollover**: `string`

***

### getRotation()

> **getRotation**(): `number` \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:54](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L54)

#### Returns

`number` \| `undefined`

***

### R()

> **R**(): [`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:18](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L18)

#### Returns

[`PDFNumber`](../wiki/@chr33s.pdf..Class.PDFNumber) \| `undefined`

***

### RC()

> **RC**(): [`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:42](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L42)

#### Returns

[`PDFHexString`](../wiki/@chr33s.pdf..Class.PDFHexString) \| [`PDFString`](../wiki/@chr33s.pdf..Class.PDFString) \| `undefined`

***

### setBackgroundColor()

> **setBackgroundColor**(`color`): `void`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:108](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L108)

#### Parameters

##### color

`number`[]

#### Returns

`void`

***

### setBorderColor()

> **setBorderColor**(`color`): `void`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:103](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L103)

#### Parameters

##### color

`number`[]

#### Returns

`void`

***

### setCaptions()

> **setCaptions**(`captions`): `void`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:113](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L113)

#### Parameters

##### captions

###### down?

`string`

###### normal

`string`

###### rollover?

`string`

#### Returns

`void`

***

### setRotation()

> **setRotation**(`rotation`): `void`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:98](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L98)

#### Parameters

##### rotation

`number`

#### Returns

`void`

***

### fromDict()

> `static` **fromDict**(`dict`): `AppearanceCharacteristics`

Defined in: [packages/pdf/src/core/annotation/appearance-characteristics.ts:11](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/appearance-characteristics.ts#L11)

#### Parameters

##### dict

[`PDFDict`](../wiki/@chr33s.pdf..Class.PDFDict)

#### Returns

`AppearanceCharacteristics`
