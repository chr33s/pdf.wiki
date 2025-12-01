[@chr33s/pdf](../wiki/Home) / [@chr33s/crypto](../wiki/Crypto) / default

# Variable: default

> `const` **default**: `object`

Defined in: [index.ts:120](https://github.com/chr33s/pdf/blob/7f3fb4056e54a46f74bde194ec7d24a23a788402/packages/crypto/src/index.ts#L120)

## Type Declaration

### AES

> **AES**: `object` = `AESHelper`

#### AES.decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### AES.encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### algo

> **algo**: `object`

#### algo.AES

> **AES**: *typeof* [`AES`](../wiki/Crypto.Class.AES)

#### algo.Blowfish

> **Blowfish**: *typeof* [`Blowfish`](../wiki/Crypto.Class.Blowfish)

#### algo.DES

> **DES**: *typeof* [`DES`](../wiki/Crypto.Class.DES)

#### algo.EvpKDF

> **EvpKDF**: *typeof* [`EvpKDF`](../wiki/Crypto.Class.EvpKDF)

#### algo.HMAC

> **HMAC**: *typeof* [`HMAC`](../wiki/Crypto.Class.HMAC)

#### algo.MD5

> **MD5**: *typeof* [`MD5`](../wiki/Crypto.Class.MD5)

#### algo.Rabbit

> **Rabbit**: *typeof* [`Rabbit`](../wiki/Crypto.Class.Rabbit)

#### algo.RabbitLegacy

> **RabbitLegacy**: *typeof* [`RabbitLegacy`](../wiki/Crypto.Class.RabbitLegacy)

#### algo.SHA1

> **SHA1**: *typeof* [`SHA1`](../wiki/Crypto.Class.SHA1)

#### algo.SHA256

> **SHA256**: *typeof* [`SHA256`](../wiki/Crypto.Class.SHA256)

#### algo.SHA512

> **SHA512**: *typeof* [`SHA512`](../wiki/Crypto.Class.SHA512)

#### algo.TripleDES

> **TripleDES**: *typeof* [`TripleDES`](../wiki/Crypto.Class.TripleDES)

### Blowfish

> **Blowfish**: `object` = `BlowfishHelper`

#### Blowfish.decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### Blowfish.encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### CipherParams

> **CipherParams**: *typeof* [`CipherParams`](../wiki/Crypto.Class.CipherParams)

### DES

> **DES**: `object` = `DESHelper`

#### DES.decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### DES.encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### enc

> **enc**: `object`

#### enc.Base64

> **Base64**: [`Encoder`](../wiki/Crypto.Interface.Encoder) & `object`

Base64 encoding strategy.

##### Type Declaration

###### \_map

> **\_map**: `string`

###### \_reverseMap?

> `optional` **\_reverseMap**: `number`[]

#### enc.Base64url

> **Base64url**: [`Encoder`](../wiki/Crypto.Interface.Encoder) & `object`

Base64url encoding strategy with URL-safe characters.

##### Type Declaration

###### \_map

> **\_map**: `string`

###### \_reverseMap?

> `optional` **\_reverseMap**: `number`[]

###### \_safe\_map

> **\_safe\_map**: `string`

###### parse()

> **parse**(`base64Str`, `urlSafe?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

###### Parameters

###### base64Str

`string`

###### urlSafe?

`boolean`

###### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

###### stringify()

> **stringify**(`wordArray`, `urlSafe?`): `string`

###### Parameters

###### wordArray

[`WordArray`](../wiki/Crypto.Class.WordArray)

###### urlSafe?

`boolean`

###### Returns

`string`

#### enc.Hex

> **Hex**: [`Encoder`](../wiki/Crypto.Interface.Encoder)

Hex encoding strategy.

#### enc.Latin1

> **Latin1**: [`Encoder`](../wiki/Crypto.Interface.Encoder)

Latin1 encoding strategy.

#### enc.Utf16

> **Utf16**: [`Encoder`](../wiki/Crypto.Interface.Encoder)

#### enc.Utf16BE

> **Utf16BE**: [`Encoder`](../wiki/Crypto.Interface.Encoder)

UTF-16 BE encoding strategy.

#### enc.Utf16LE

> **Utf16LE**: [`Encoder`](../wiki/Crypto.Interface.Encoder)

UTF-16 LE encoding strategy.

#### enc.Utf8

> **Utf8**: [`Encoder`](../wiki/Crypto.Interface.Encoder)

UTF-8 encoding strategy.

### EvpKDF()

> **EvpKDF**: (`password`, `salt`, `cfg?`) => [`WordArray`](../wiki/Crypto.Class.WordArray) = `evpKDF`

Derives a key from a password.

#### Parameters

##### password

The password.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### salt

A salt.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### cfg?

[`EvpKDFConfig`](../wiki/Crypto.Interface.EvpKDFConfig)

Configuration options.

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The derived key.

### format

> **format**: `object`

#### format.OpenSSL

> **OpenSSL**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat) = `OpenSSLFormatter`

### HmacMD5()

> **HmacMD5**: (`message`, `key`) => [`WordArray`](../wiki/Crypto.Class.WordArray)

Shortcut function to the HMAC's object interface.

#### Parameters

##### message

The message to hash.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### key

The secret key.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The HMAC.

### HmacSHA1()

> **HmacSHA1**: (`message`, `key`) => [`WordArray`](../wiki/Crypto.Class.WordArray)

Shortcut function to the HMAC's object interface.

#### Parameters

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### HmacSHA256()

> **HmacSHA256**: (`message`, `key`) => [`WordArray`](../wiki/Crypto.Class.WordArray)

Shortcut function to the HMAC's object interface.

#### Parameters

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### HmacSHA512()

> **HmacSHA512**: (`message`, `key`) => [`WordArray`](../wiki/Crypto.Class.WordArray)

Shortcut function to the HMAC's object interface.

#### Parameters

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

##### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### kdf

> **kdf**: `object`

#### kdf.OpenSSL

> **OpenSSL**: [`KDF`](../wiki/Crypto.Interface.KDF) = `OpenSSLKdf`

### lib

> **lib**: `object`

#### lib.BufferedBlockAlgorithm

> **BufferedBlockAlgorithm**: *typeof* [`BufferedBlockAlgorithm`](../wiki/Crypto.Class.BufferedBlockAlgorithm)

#### lib.Hasher

> **Hasher**: *typeof* [`Hasher`](../wiki/Crypto.Class.Hasher)

#### lib.WordArray

> **WordArray**: *typeof* [`WordArray`](../wiki/Crypto.Class.WordArray)

### MD5()

> **MD5**: (`message`) => [`WordArray`](../wiki/Crypto.Class.WordArray) = `md5`

Shortcut function to the hasher's object interface.

#### Parameters

##### message

The message to hash.

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

The hash.

### mode

> **mode**: `object`

#### mode.CBC

> **CBC**: *typeof* [`CBC`](../wiki/Crypto.Class.CBC)

#### mode.ECB

> **ECB**: `object`

#### mode.ECB.Decryptor

> **Decryptor**: *typeof* `ECBDecryptor` = `ECBDecryptor`

#### mode.ECB.Encryptor

> **Encryptor**: *typeof* `ECBEncryptor` = `ECBEncryptor`

#### mode.ECB.createDecryptor()

> **createDecryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

##### Parameters

###### cipher

[`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

###### iv?

`number`[]

##### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

#### mode.ECB.createEncryptor()

> **createEncryptor**(`cipher`, `iv?`): [`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

##### Parameters

###### cipher

[`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

###### iv?

`number`[]

##### Returns

[`BlockCipherMode`](../wiki/Crypto.Class.BlockCipherMode)

### pad

> **pad**: `object`

#### pad.NoPadding

> **NoPadding**: [`Padding`](../wiki/Crypto.Interface.Padding)

A noop padding strategy.

#### pad.Pkcs7

> **Pkcs7**: [`Padding`](../wiki/Crypto.Interface.Padding)

PKCS #5/7 padding strategy.

### PasswordBasedCipher

> **PasswordBasedCipher**: `object`

A serializable cipher wrapper that derives the key from a password.

#### PasswordBasedCipher.cfg

> **cfg**: `object`

#### PasswordBasedCipher.cfg.format

> **format**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

#### PasswordBasedCipher.cfg.kdf

> **kdf**: [`KDF`](../wiki/Crypto.Interface.KDF)

#### PasswordBasedCipher.decrypt()

> **decrypt**(`CipherClass`, `ciphertext`, `password`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Decrypts serialized ciphertext using a password.

##### Parameters

###### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### password

`string`

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### PasswordBasedCipher.encrypt()

> **encrypt**(`CipherClass`, `message`, `password`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

Encrypts a message using a password.

##### Parameters

###### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### password

`string`

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### Rabbit

> **Rabbit**: `object` = `RabbitHelper`

#### Rabbit.decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### Rabbit.encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### RabbitLegacy

> **RabbitLegacy**: `object` = `RabbitLegacyHelper`

#### RabbitLegacy.decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### RabbitLegacy.encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### RC4

> **RC4**: `object` = `RC4Helper`

#### RC4.decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### RC4.encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### SerializableCipher

> **SerializableCipher**: `object`

A cipher wrapper that returns ciphertext as a serializable cipher params object.

#### SerializableCipher.cfg

> **cfg**: `object`

#### SerializableCipher.cfg.format

> **format**: [`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

#### SerializableCipher.\_parse()

> **\_parse**(`ciphertext`, `format`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### format

[`CipherFormat`](../wiki/Crypto.Interface.CipherFormat)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

#### SerializableCipher.decrypt()

> **decrypt**(`CipherClass`, `ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

Decrypts serialized ciphertext.

##### Parameters

###### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### SerializableCipher.encrypt()

> **encrypt**(`CipherClass`, `message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

Encrypts a message.

##### Parameters

###### CipherClass

*typeof* [`BlockCipher`](../wiki/Crypto.Class.BlockCipher)

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

[`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### SHA1()

> **SHA1**: (`message`) => [`WordArray`](../wiki/Crypto.Class.WordArray) = `sha1`

Shortcut function to the hasher's object interface.

#### Parameters

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### SHA256()

> **SHA256**: (`message`) => [`WordArray`](../wiki/Crypto.Class.WordArray) = `sha256`

Shortcut function to the hasher's object interface.

#### Parameters

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### SHA512()

> **SHA512**: (`message`) => [`WordArray`](../wiki/Crypto.Class.WordArray) = `sha512`

Shortcut function to the hasher's object interface.

#### Parameters

##### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

#### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

### TripleDES

> **TripleDES**: `object` = `TripleDESHelper`

#### TripleDES.decrypt()

> **decrypt**(`ciphertext`, `key`, `cfg?`): [`WordArray`](../wiki/Crypto.Class.WordArray)

##### Parameters

###### ciphertext

`string` | [`CipherParams`](../wiki/Crypto.Class.CipherParams)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`WordArray`](../wiki/Crypto.Class.WordArray)

#### TripleDES.encrypt()

> **encrypt**(`message`, `key`, `cfg?`): [`CipherParams`](../wiki/Crypto.Class.CipherParams)

##### Parameters

###### message

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### key

`string` | [`WordArray`](../wiki/Crypto.Class.WordArray)

###### cfg?

[`CipherConfig`](../wiki/Crypto.Interface.CipherConfig)

##### Returns

[`CipherParams`](../wiki/Crypto.Class.CipherParams)

### x64

> **x64**: `object`

#### x64.Word

> **Word**: *typeof* [`X64Word`](../wiki/Crypto.Class.X64Word) = `X64Word`

#### x64.WordArray

> **WordArray**: *typeof* [`X64WordArray`](../wiki/Crypto.Class.X64WordArray) = `X64WordArray`
