[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / AnnotationFlags

# Variable: AnnotationFlags

> `const` **AnnotationFlags**: `object` = `annotationFlags`

Defined in: [packages/pdf/src/core/annotation/flags.ts:92](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/annotation/flags.ts#L92)

## Type Declaration

### Hidden

> `readonly` **Hidden**: `number`

If set, do not display or print the annotation or allow it to interact with
the user, regardless of its annotation type or whether an annotation
handler is available.

In cases where screen space is limited, the ability to hide and show
annotations selectively can be used in combination with appearance streams
to display auxiliary pop-up information similar in function to online help
systems.

### Invisible

> `readonly` **Invisible**: `number`

If set, do not display the annotation if it does not belong to one of the
standard annotation types and no annotation handler is available. If clear,
display such an unknown annotation using an appearance stream specified by
its appearance dictionary, if any.

### Locked

> `readonly` **Locked**: `number`

If set, do not allow the annotation to be deleted or its properties
(including position and size) to be modified by the user. However, this
flag does not restrict changes to the annotation’s contents, such as the
value of a form field.

### LockedContents

> `readonly` **LockedContents**: `number`

If set, do not allow the contents of the annotation to be modified by the
user. This flag does not restrict deletion of the annotation or changes to
other annotation properties, such as position and size.

### NoRotate

> `readonly` **NoRotate**: `number`

If set, do not rotate the annotation’s appearance to match the rotation of
the page. The upper-left corner of the annotation rectangle shall remain in
a fixed location on the page, regardless of the page rotation.

### NoView

> `readonly` **NoView**: `number`

If set, do not display the annotation on the screen or allow it to interact
with the user. The annotation may be printed (depending on the setting of
the Print flag) but should be considered hidden for purposes of on-screen
display and user interaction.

### NoZoom

> `readonly` **NoZoom**: `number`

If set, do not scale the annotation’s appearance to match the magnification
of the page. The location of the annotation on the page (defined by the
upper-left corner of its annotation rectangle) shall remain fixed,
regardless of the page magnification.

### Print

> `readonly` **Print**: `number`

If set, print the annotation when the page is printed. If clear, never
print the annotation, regardless of whether it is displayed on the screen.

This can be useful for annotations representing interactive pushbuttons,
which would serve no meaningful purpose on the printed page.

### ReadOnly

> `readonly` **ReadOnly**: `number`

If set, do not allow the annotation to interact with the user. The
annotation may be displayed or printed (depending on the settings of the
NoView and Print flags) but should not respond to mouse clicks or change
its appearance in response to mouse motions.

This flag shall be ignored for widget annotations; its function is
subsumed by the ReadOnly flag of the associated form field.

### ToggleNoView

> `readonly` **ToggleNoView**: `number`

If set, invert the interpretation of the NoView flag for certain events.

A typical use is to have an annotation that appears only when a mouse
cursor is held over it.
