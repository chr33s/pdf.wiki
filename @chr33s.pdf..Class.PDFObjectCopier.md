[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / PDFObjectCopier

# Class: PDFObjectCopier

Defined in: [packages/pdf/src/core/pdf-object-copier.ts:31](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/pdf-object-copier.ts#L31)

PDFObjectCopier copies PDFObjects from a src context to a dest context.
The primary use case for this is to copy pages between PDFs.

_Copying_ an object with a PDFObjectCopier is different from _cloning_ an
object with its [[PDFObject.clone]] method:

```
  const src: PDFContext = ...
  const dest: PDFContext = ...
  const originalObject: PDFObject = ...
  const copiedObject = PDFObjectCopier.for(src, dest).copy(originalObject);
  const clonedObject = originalObject.clone();
```

Copying an object is equivalent to cloning it and then copying over any other
objects that it references. Note that only dictionaries, arrays, and streams
(or structures build from them) can contain indirect references to other
objects. Copying a PDFObject that is not a dictionary, array, or stream is
supported, but is equivalent to cloning it.

## Methods

### copy()

> **copy**\<`T`\>(`object`): `T`

Defined in: [packages/pdf/src/core/pdf-object-copier.ts:44](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/pdf-object-copier.ts#L44)

#### Type Parameters

##### T

`T` *extends* [`PDFObject`](../wiki/@chr33s.pdf..Class.PDFObject)

#### Parameters

##### object

`T`

#### Returns

`T`

***

### for()

> `static` **for**(`src`, `dest`): `PDFObjectCopier`

Defined in: [packages/pdf/src/core/pdf-object-copier.ts:32](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/core/pdf-object-copier.ts#L32)

#### Parameters

##### src

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

##### dest

[`PDFContext`](../wiki/@chr33s.pdf..Class.PDFContext)

#### Returns

`PDFObjectCopier`
