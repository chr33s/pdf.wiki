[@chr33s/pdf](../wiki/Home) / [@chr33s/unicode-trie](../wiki/UnicodeTrie) / builder

# Class: builder

Defined in: [builder.ts:157](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/builder.ts#L157)

## Constructors

### Constructor

> **new builder**(`initialValue`, `errorValue`): `UnicodeTrieBuilder`

Defined in: [builder.ts:172](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/builder.ts#L172)

#### Parameters

##### initialValue

`number` | `null`

##### errorValue

`number` | `null`

#### Returns

`UnicodeTrieBuilder`

## Methods

### freeze()

> **freeze**(): [`default`](../wiki/UnicodeTrie.Class.default)

Defined in: [builder.ts:904](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/builder.ts#L904)

#### Returns

[`default`](../wiki/UnicodeTrie.Class.default)

***

### get()

> **get**(`c`, `fromLSCP`): `number`

Defined in: [builder.ts:422](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/builder.ts#L422)

#### Parameters

##### c

`number`

##### fromLSCP

`boolean` | `null`

#### Returns

`number`

***

### set()

> **set**(`codePoint`, `value`): `this`

Defined in: [builder.ts:284](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/builder.ts#L284)

#### Parameters

##### codePoint

`number`

##### value

`number`

#### Returns

`this`

***

### setRange()

> **setRange**(`start`, `end`, `value`, `overwrite`): `this`

Defined in: [builder.ts:298](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/builder.ts#L298)

#### Parameters

##### start

`number`

##### end

`number`

##### value

`number`

##### overwrite

`boolean` | `null`

#### Returns

`this`

***

### toBuffer()

> **toBuffer**(): `Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

Defined in: [builder.ts:987](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/unicode-trie/src/builder.ts#L987)

#### Returns

`Promise`\<`Buffer`\<`ArrayBufferLike`\>\>
