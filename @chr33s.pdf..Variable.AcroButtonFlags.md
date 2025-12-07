[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / AcroButtonFlags

# Variable: AcroButtonFlags

> `const` **AcroButtonFlags**: `object` = `acroButtonFlags`

Defined in: [packages/pdf/src/core/acroform/flags.ts:60](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/acroform/flags.ts#L60)

## Type Declaration

### NoToggleToOff

> `readonly` **NoToggleToOff**: `number`

(Radio buttons only) If set, exactly one radio button shall be selected at
all times; selecting the currently selected button has no effect. If clear,
clicking the selected button deselects it, leaving no button selected.

### PushButton

> `readonly` **PushButton**: `number`

If set, the field is a pushbutton that does not retain a permanent value.

### Radio

> `readonly` **Radio**: `number`

If set, the field is a set of radio buttons; if clear, the field is a check
box. This flag may be set only if the Pushbutton flag is clear.

### RadiosInUnison

> `readonly` **RadiosInUnison**: `number`

If set, a group of radio buttons within a radio button field that use the
same value for the on state will turn on and off in unison; that is if one
is checked, they are all checked. If clear, the buttons are mutually
exclusive (the same behavior as HTML radio buttons).
