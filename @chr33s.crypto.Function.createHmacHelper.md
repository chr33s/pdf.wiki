[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / createHmacHelper

# Function: createHmacHelper()

> **createHmacHelper**(`HasherClass`): (`message`, `key`) => [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [hmac.ts:119](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/crypto/src/hmac.ts#L119)

Creates a shortcut function to the HMAC's object interface.

## Parameters

### HasherClass

[`HasherClass`](../wiki/@chr33s.crypto.TypeAlias.HasherClass)

The hasher class to use in this HMAC helper.

## Returns

The shortcut function.

> (`message`, `key`): [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### Parameters

#### message

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

#### key

`string` | [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

### Returns

[`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)
