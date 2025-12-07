[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/@chr33s.pdf) / [](@chr33s.pdf..md) / Cache

# Class: Cache\<T\>

Defined in: [packages/pdf/src/utils/cache.ts:1](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/cache.ts#L1)

## Type Parameters

### T

`T`

## Methods

### access()

> **access**(): `T`

Defined in: [packages/pdf/src/utils/cache.ts:18](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/cache.ts#L18)

#### Returns

`T`

***

### accessAsync()

> **accessAsync**(): `Promise`\<`T`\>

Defined in: [packages/pdf/src/utils/cache.ts:31](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/cache.ts#L31)

#### Returns

`Promise`\<`T`\>

***

### getValue()

> **getValue**(): `T` \| `undefined`

Defined in: [packages/pdf/src/utils/cache.ts:14](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/cache.ts#L14)

#### Returns

`T` \| `undefined`

***

### invalidate()

> **invalidate**(): `void`

Defined in: [packages/pdf/src/utils/cache.ts:46](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/cache.ts#L46)

#### Returns

`void`

***

### populatedBy()

> `readonly` `static` **populatedBy**\<`T`\>(`populate`): `Cache`\<`T`\>

Defined in: [packages/pdf/src/utils/cache.ts:2](https://github.com/chr33s/pdf/blob/d6835336d1efbc97010b4af6809f71d5f2bc0444/packages/pdf/src/utils/cache.ts#L2)

#### Type Parameters

##### T

`T`

#### Parameters

##### populate

() => `T` \| `Promise`\<`T`\>

#### Returns

`Cache`\<`T`\>
