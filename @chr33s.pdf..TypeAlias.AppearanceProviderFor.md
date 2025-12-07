[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / AppearanceProviderFor

# Type Alias: AppearanceProviderFor\<T\>

> **AppearanceProviderFor**\<`T`\> = `T` *extends* [`PDFCheckBox`](../wiki/@chr33s.pdf..Class.PDFCheckBox) ? `CheckBoxAppearanceProvider` : `T` *extends* [`PDFRadioGroup`](../wiki/@chr33s.pdf..Class.PDFRadioGroup) ? `RadioGroupAppearanceProvider` : `T` *extends* [`PDFButton`](../wiki/@chr33s.pdf..Class.PDFButton) ? `ButtonAppearanceProvider` : `T` *extends* [`PDFDropdown`](../wiki/@chr33s.pdf..Class.PDFDropdown) ? `DropdownAppearanceProvider` : `T` *extends* [`PDFOptionList`](../wiki/@chr33s.pdf..Class.PDFOptionList) ? `OptionListAppearanceProvider` : `T` *extends* [`PDFTextField`](../wiki/@chr33s.pdf..Class.PDFTextField) ? `TextFieldAppearanceProvider` : `T` *extends* [`PDFSignature`](../wiki/@chr33s.pdf..Class.PDFSignature) ? `SignatureAppearanceProvider` : `never`

Defined in: [packages/pdf/src/api/form/appearances.ts:86](https://github.com/chr33s/pdf/blob/29ddc0bab334768caff3ee9426cfe58ac4bbcf27/packages/pdf/src/api/form/appearances.ts#L86)

## Type Parameters

### T

`T` *extends* [`PDFField`](../wiki/@chr33s.pdf..Class.PDFField)
