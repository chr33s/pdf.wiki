[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / decodeFromBase64DataUri

# Function: decodeFromBase64DataUri()

> **decodeFromBase64DataUri**(`dataUri`): `Uint8Array`

Defined in: [packages/pdf/src/utils/base64.ts:84](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/base64.ts#L84)

If the `dataUri` input is a data URI, then the data URI prefix must not be
longer than 100 characters, or this function will fail to decode it.

## Parameters

### dataUri

`string`

a base64 data URI or plain base64 string

## Returns

`Uint8Array`

a Uint8Array containing the decoded input
