[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / SecurityOptions

# Interface: SecurityOptions

Defined in: [packages/pdf/src/core/security/pdf-security.ts:47](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L47)

Interface options for security
 SecurityOptions

## Properties

### ownerPassword?

> `optional` **ownerPassword**: `string`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:53](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L53)

Password that provides unlimited access to the encrypted document.

Opening encrypted document with owner password allows full (owner) access to the document

***

### permissions?

> `optional` **permissions**: `UserPermissions`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:64](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L64)

Object representing type of user permission enforced on the document

#### Link

UserPermissions

***

### userPassword?

> `optional` **userPassword**: `string`

Defined in: [packages/pdf/src/core/security/pdf-security.ts:59](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/security/pdf-security.ts#L59)

Password that restricts reader according to the defined permissions.

Opening encrypted document with user password will have limitations in accordance to the permission defined.
