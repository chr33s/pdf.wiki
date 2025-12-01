[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf](../wiki/Pdf) / Cache

# Class: Cache\<T\>

Defined in: [packages/pdf/src/utils/cache.ts:1](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/cache.ts#L1)

## Type Parameters

### T

`T`

## Methods

### access()

> **access**(): `T`

Defined in: [packages/pdf/src/utils/cache.ts:16](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/cache.ts#L16)

#### Returns

`T`

***

### getValue()

> **getValue**(): `T` \| `undefined`

Defined in: [packages/pdf/src/utils/cache.ts:12](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/cache.ts#L12)

#### Returns

`T` \| `undefined`

***

### invalidate()

> **invalidate**(): `void`

Defined in: [packages/pdf/src/utils/cache.ts:21](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/cache.ts#L21)

#### Returns

`void`

***

### populatedBy()

> `readonly` `static` **populatedBy**\<`T`\>(`populate`): `Cache`\<`T`\>

Defined in: [packages/pdf/src/utils/cache.ts:2](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/pdf/src/utils/cache.ts#L2)

#### Type Parameters

##### T

`T`

#### Parameters

##### populate

() => `T`

#### Returns

`Cache`\<`T`\>
