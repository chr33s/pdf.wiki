[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / AppearanceProviderFor

# Type Alias: AppearanceProviderFor\<T\>

> **AppearanceProviderFor**\<`T`\> = `T` *extends* [`PDFCheckBox`](../wiki/Pdf.Class.PDFCheckBox) ? `CheckBoxAppearanceProvider` : `T` *extends* [`PDFRadioGroup`](../wiki/Pdf.Class.PDFRadioGroup) ? `RadioGroupAppearanceProvider` : `T` *extends* [`PDFButton`](../wiki/Pdf.Class.PDFButton) ? `ButtonAppearanceProvider` : `T` *extends* [`PDFDropdown`](../wiki/Pdf.Class.PDFDropdown) ? `DropdownAppearanceProvider` : `T` *extends* [`PDFOptionList`](../wiki/Pdf.Class.PDFOptionList) ? `OptionListAppearanceProvider` : `T` *extends* [`PDFTextField`](../wiki/Pdf.Class.PDFTextField) ? `TextFieldAppearanceProvider` : `T` *extends* [`PDFSignature`](../wiki/Pdf.Class.PDFSignature) ? `SignatureAppearanceProvider` : `never`

Defined in: [packages/pdf/src/api/form/appearances.ts:86](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/api/form/appearances.ts#L86)

## Type Parameters

### T

`T` *extends* [`PDFField`](../wiki/Pdf.Class.PDFField)
