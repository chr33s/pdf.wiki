[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / PDFObjectCopier

# Class: PDFObjectCopier

Defined in: [packages/pdf/src/core/pdf-object-copier.ts:31](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-object-copier.ts#L31)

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

Defined in: [packages/pdf/src/core/pdf-object-copier.ts:44](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-object-copier.ts#L44)

#### Type Parameters

##### T

`T` *extends* [`PDFObject`](../wiki/Pdf.Class.PDFObject)

#### Parameters

##### object

`T`

#### Returns

`T`

***

### for()

> `static` **for**(`src`, `dest`): `PDFObjectCopier`

Defined in: [packages/pdf/src/core/pdf-object-copier.ts:32](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/core/pdf-object-copier.ts#L32)

#### Parameters

##### src

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

##### dest

[`PDFContext`](../wiki/Pdf.Class.PDFContext)

#### Returns

`PDFObjectCopier`
