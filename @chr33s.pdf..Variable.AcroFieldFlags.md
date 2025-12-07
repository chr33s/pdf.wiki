[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / AcroFieldFlags

# Variable: AcroFieldFlags

> `const` **AcroFieldFlags**: `object` = `acroFieldFlags`

Defined in: [packages/pdf/src/core/acroform/flags.ts:27](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/core/acroform/flags.ts#L27)

## Type Declaration

### NoExport

> `readonly` **NoExport**: `number`

If set, the field shall not be exported by a submit-form action
(see 12.7.5.2, "Submit-Form Action").

### ReadOnly

> `readonly` **ReadOnly**: `number`

If set, the user may not change the value of the field. Any associated
widget annotations will not interact with the user; that is, they will not
respond to mouse clicks or change their appearance in response to mouse
motions. This flag is useful for fields whose values are computed or
imported from a database.

### Required

> `readonly` **Required**: `number`

If set, the field shall have a value at the time it is exported by a
submit-form action (see 12.7.5.2, "Submit-Form Action").
