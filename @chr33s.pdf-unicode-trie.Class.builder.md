[@chr33s/pdf](../wiki/Home) / [@chr33s/pdf-unicode-trie](../wiki/@chr33s.pdf-unicode-trie) / builder

# Class: builder

Defined in: [builder.ts:158](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/unicode-trie/src/builder.ts#L158)

## Constructors

### Constructor

> **new builder**(`initialValue`, `errorValue`): `UnicodeTrieBuilder`

Defined in: [builder.ts:173](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/unicode-trie/src/builder.ts#L173)

#### Parameters

##### initialValue

`number` | `null`

##### errorValue

`number` | `null`

#### Returns

`UnicodeTrieBuilder`

## Methods

### freeze()

> **freeze**(): [`default`](../wiki/@chr33s.pdf-unicode-trie.Class.default)

Defined in: [builder.ts:905](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/unicode-trie/src/builder.ts#L905)

#### Returns

[`default`](../wiki/@chr33s.pdf-unicode-trie.Class.default)

***

### get()

> **get**(`c`, `fromLSCP`): `number`

Defined in: [builder.ts:423](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/unicode-trie/src/builder.ts#L423)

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

Defined in: [builder.ts:285](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/unicode-trie/src/builder.ts#L285)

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

Defined in: [builder.ts:299](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/unicode-trie/src/builder.ts#L299)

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

Defined in: [builder.ts:988](https://github.com/chr33s/pdf/blob/24f2bf44c1021838d2a855c06d5a2bfa13f3f20e/packages/unicode-trie/src/builder.ts#L988)

#### Returns

`Promise`\<`Buffer`\<`ArrayBufferLike`\>\>
