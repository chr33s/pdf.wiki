[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / HMAC

# Class: HMAC

Defined in: [hmac.ts:15](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/hmac.ts#L15)

HMAC algorithm implementation.

## Constructors

### Constructor

> **new HMAC**(`HasherClass`, `key`): `HMAC`

Defined in: [hmac.ts:26](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/hmac.ts#L26)

Initializes a newly created HMAC.

#### Parameters

##### HasherClass

[`HasherClass`](../wiki/Crypto.TypeAlias.HasherClass)

The hash algorithm class to use.

##### key

The secret key.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

`HMAC`

## Methods

### finalize()

> **finalize**(`messageUpdate?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [hmac.ts:103](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/hmac.ts#L103)

Finalizes the HMAC computation.
Note that the finalize operation is effectively a destructive, read-once operation.

#### Parameters

##### messageUpdate?

A final message update.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The HMAC.

***

### reset()

> **reset**(): `void`

Defined in: [hmac.ts:79](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/hmac.ts#L79)

Resets this HMAC to its initial state.

#### Returns

`void`

***

### update()

> **update**(`messageUpdate`): `this`

Defined in: [hmac.ts:91](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/hmac.ts#L91)

Updates this HMAC with a message.

#### Parameters

##### messageUpdate

The message to append.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

`this`

This HMAC instance.

***

### create()

> `static` **create**(`HasherClass`, `key`): `HMAC`

Defined in: [hmac.ts:72](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/hmac.ts#L72)

Creates a new HMAC instance

#### Parameters

##### HasherClass

[`HasherClass`](../wiki/Crypto.TypeAlias.HasherClass)

##### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

`HMAC`
