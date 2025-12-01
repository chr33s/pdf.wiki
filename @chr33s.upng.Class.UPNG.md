[@chr33s/pdf](../wiki/Home) / [@chr33s/upng](../wiki/@chr33s.upng) / UPNG

# Class: UPNG

Defined in: [upng.ts:8](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/upng/src/upng.ts#L8)

## Constructors

### Constructor

> **new UPNG**(): `UPNG`

#### Returns

`UPNG`

## Methods

### decode()

> `static` **decode**(`buff`): [`Image`](../wiki/@chr33s.upng.Interface.Image)

Defined in: [upng.ts:222](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/upng/src/upng.ts#L222)

#### Parameters

##### buff

`ArrayBuffer`

#### Returns

[`Image`](../wiki/@chr33s.upng.Interface.Image)

***

### encode()

> `static` **encode**(`bufs`, `w`, `h`, `cnum`, `dels?`, `tabs?`, `forbidPlte?`): `Promise`\<`ArrayBuffer`\>

Defined in: [upng.ts:721](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/upng/src/upng.ts#L721)

#### Parameters

##### bufs

`ArrayBuffer`[]

##### w

`number`

##### h

`number`

##### cnum

`number`

##### dels?

`number`[]

##### tabs?

[`ImageTabs`](../wiki/@chr33s.upng.Interface.ImageTabs)

##### forbidPlte?

`boolean`

#### Returns

`Promise`\<`ArrayBuffer`\>

***

### encodeLL()

> `static` **encodeLL**(`bufs`, `w`, `h`, `cc`, `ac`, `depth`, `dels?`, `tabs?`): `Promise`\<`ArrayBuffer`\>

Defined in: [upng.ts:757](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/upng/src/upng.ts#L757)

#### Parameters

##### bufs

`ArrayBuffer`[]

##### w

`number`

##### h

`number`

##### cc

`number`

##### ac

`number`

##### depth

`number`

##### dels?

`number`[]

##### tabs?

[`ImageTabs`](../wiki/@chr33s.upng.Interface.ImageTabs)

#### Returns

`Promise`\<`ArrayBuffer`\>

***

### toRGBA8()

> `static` **toRGBA8**(`out`): `ArrayBuffer`[]

Defined in: [upng.ts:9](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/upng/src/upng.ts#L9)

#### Parameters

##### out

[`Image`](../wiki/@chr33s.upng.Interface.Image)

#### Returns

`ArrayBuffer`[]
