[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/@chr33s.crypto) / createHmacHelper

# Function: createHmacHelper()

> **createHmacHelper**(`HasherClass`): (`message`, `key`) => [`WordArray`](../wiki/@chr33s.crypto.Class.WordArray)

Defined in: [hmac.ts:119](https://github.com/chr33s/pdf/blob/da9025ae37699a66d0b14b90a4e85a0a14cd4820/packages/crypto/src/hmac.ts#L119)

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
