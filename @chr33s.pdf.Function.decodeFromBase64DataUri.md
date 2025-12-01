[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / decodeFromBase64DataUri

# Function: decodeFromBase64DataUri()

> **decodeFromBase64DataUri**(`dataUri`): `Uint8Array`

Defined in: [packages/pdf/src/utils/base64.ts:84](https://github.com/chr33s/pdf/blob/8d48a9aa20af336395a5025b79ede4dcaa8b2d12/packages/pdf/src/utils/base64.ts#L84)

If the `dataUri` input is a data URI, then the data URI prefix must not be
longer than 100 characters, or this function will fail to decode it.

## Parameters

### dataUri

`string`

a base64 data URI or plain base64 string

## Returns

`Uint8Array`

a Uint8Array containing the decoded input
