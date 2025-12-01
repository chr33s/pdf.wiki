[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / createHmacHelper

# Function: createHmacHelper()

> **createHmacHelper**(`HasherClass`): (`message`, `key`) => [`WordArray`](../wiki/Crypto.Class.WordArray)

Defined in: [hmac.ts:119](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/hmac.ts#L119)

Creates a shortcut function to the HMAC's object interface.

## Parameters

### HasherClass

[`HasherClass`](../wiki/Crypto.TypeAlias.HasherClass)

The hasher class to use in this HMAC helper.

## Returns

The shortcut function.

> (`message`, `key`): [`WordArray`](../wiki/Crypto.Class.WordArray)

### Parameters

#### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)
