[@chr33s/pdf](../wiki/Home) / [@chr33s/unicode-trie](../wiki/UnicodeTrie) / default

# Class: default

Defined in: [unicode-trie.ts:66](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L66)

## Properties

### data

> `readonly` **data**: `Uint32Array`

Defined in: [unicode-trie.ts:67](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L67)

***

### errorValue

> `readonly` **errorValue**: `number`

Defined in: [unicode-trie.ts:69](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L69)

***

### highStart

> `readonly` **highStart**: `number`

Defined in: [unicode-trie.ts:68](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L68)

## Methods

### get()

> **get**(`codePoint`): `number`

Defined in: [unicode-trie.ts:120](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L120)

#### Parameters

##### codePoint

`number`

#### Returns

`number`

***

### create()

> `static` **create**(`source`): `Promise`\<`UnicodeTrie`\>

Defined in: [unicode-trie.ts:113](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L113)

Create a UnicodeTrie from any supported source (async)

#### Parameters

##### source

[`UnicodeTrieInit`](../wiki/UnicodeTrie.TypeAlias.UnicodeTrieInit)

#### Returns

`Promise`\<`UnicodeTrie`\>

***

### fromBuffer()

> `static` **fromBuffer**(`source`): `Promise`\<`UnicodeTrie`\>

Defined in: [unicode-trie.ts:89](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L89)

Create a UnicodeTrie from compressed binary data (async)

#### Parameters

##### source

`ArrayBufferLike` | `ArrayBufferView`\<`ArrayBufferLike`\>

#### Returns

`Promise`\<`UnicodeTrie`\>

***

### fromJSON()

> `static` **fromJSON**(`source`): `UnicodeTrie`

Defined in: [unicode-trie.ts:80](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/unicode-trie.ts#L80)

Create a UnicodeTrie from a JSON object (synchronous)

#### Parameters

##### source

[`UnicodeTrieJSON`](../wiki/UnicodeTrie.TypeAlias.UnicodeTrieJSON)

#### Returns

`UnicodeTrie`
