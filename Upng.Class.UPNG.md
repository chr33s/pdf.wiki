[@chr33s/pdf](../wiki/Home) / [@chr33s/upng](../wiki/Upng) / UPNG

# Class: UPNG

Defined in: [upng.ts:8](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/upng/src/upng.ts#L8)

## Constructors

### Constructor

> **new UPNG**(): `UPNG`

#### Returns

`UPNG`

## Methods

### decode()

> `static` **decode**(`buff`): [`Image`](../wiki/Upng.Interface.Image)

Defined in: [upng.ts:222](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/upng/src/upng.ts#L222)

#### Parameters

##### buff

`ArrayBuffer`

#### Returns

[`Image`](../wiki/Upng.Interface.Image)

***

### encode()

> `static` **encode**(`bufs`, `w`, `h`, `cnum`, `dels?`, `tabs?`, `forbidPlte?`): `Promise`\<`ArrayBuffer`\>

Defined in: [upng.ts:721](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/upng/src/upng.ts#L721)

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

[`ImageTabs`](../wiki/Upng.Interface.ImageTabs)

##### forbidPlte?

`boolean`

#### Returns

`Promise`\<`ArrayBuffer`\>

***

### encodeLL()

> `static` **encodeLL**(`bufs`, `w`, `h`, `cc`, `ac`, `depth`, `dels?`, `tabs?`): `Promise`\<`ArrayBuffer`\>

Defined in: [upng.ts:757](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/upng/src/upng.ts#L757)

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

[`ImageTabs`](../wiki/Upng.Interface.ImageTabs)

#### Returns

`Promise`\<`ArrayBuffer`\>

***

### toRGBA8()

> `static` **toRGBA8**(`out`): `ArrayBuffer`[]

Defined in: [upng.ts:9](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/upng/src/upng.ts#L9)

#### Parameters

##### out

[`Image`](../wiki/Upng.Interface.Image)

#### Returns

`ArrayBuffer`[]
