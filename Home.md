# Class: CPF

An immutable class to represent CPF documents.

## Implements

- `Evaluable`

## Table of contents

### Constructors

- [constructor](#constructor)

### Properties

- [#digits](##digits)
- [#hashCode](##hashcode)
- [#seed](##seed)
- [Nil](#nil)

### Accessors

- [length](#length)
- [size](#size)

### Methods

- [[iterator]](#[iterator])
- [checkValidity](#checkvalidity)
- [equals](#equals)
- [format](#format)
- [getValidity](#getvalidity)
- [hashCode](#hashcode)
- [toArray](#toarray)
- [toJSON](#tojson)
- [toString](#tostring)
- [create](#create)
- [from](#from)
- [getCheckDigit](#getcheckdigit)

## Constructors

### constructor

• **new CPF**(`digits?`): [`CPF`]()

Creates a new immutable instance of CPF.

#### Parameters

| Name     | Type                   | Default value | Description           |
| :------- | :--------------------- | :------------ | :-------------------- |
| `digits` | `Iterable`\<`number`\> | `[]`          | The digits of the CPF |

#### Returns

[`CPF`]()

## Properties

### #digits

• `Private` **#digits**: `number`[] = `[]`

---

### #hashCode

• `Private` **#hashCode**: `null` \| `number` = `null`

---

### #seed

▪ `Static` `Private` **#seed**: `number`

A seed for the hashing algorithm

---

### Nil

▪ `Static` `Readonly` **Nil**: [`CPF`]()

An empty instance of CPF.

## Accessors

### length

• `get` **length**(): `number`

The number of digits in the CPF.

#### Returns

`number`

---

### size

• `get` **size**(): `number`

The number of digits in the CPF.

#### Returns

`number`

**`Deprecated`**

Use `length` property instead

## Methods

### [iterator]

▸ **[iterator]**(): `Generator`\<`number`, `void`, `void`\>

Iterates over the digits of the CPF.

#### Returns

`Generator`\<`number`, `void`, `void`\>

---

### checkValidity

▸ **checkValidity**(): `boolean`

Check if the CPF is valid. A CPF is valid if they have 11 digits and
the two last digits satisfies the [validation algorithm][CPF].

[CPF]: https://pt.wikipedia.org/wiki/Cadastro_de_pessoas_f%C3%ADsicas#D%C3%ADgitos_verificadores

#### Returns

`boolean`

`true` if the CPF is valid, `false` otherwise.

---

### equals

▸ **equals**(`other`): `boolean`

#### Parameters

| Name    | Type      |
| :------ | :-------- |
| `other` | `unknown` |

#### Returns

`boolean`

#### Implementation of

Evaluable.equals

---

### format

▸ **format**(): `string`

Formats the CPF in the standard pattern "###.###.###-##".

#### Returns

`string`

a formatted string.

---

### getValidity

▸ **getValidity**(): `Object`

Returns an object that represents the state of validity of the CPF, with
the following properties:

- `valueMissing`: true if the count of CPF digits is zero;
- `tooShort`: true if the count of CPF digits between, inclusively, one
  and ten;
- `typeMismatch`: true if the number of digits is eleven but the checkdigit
  algorithm fails.

#### Returns

`Object`

the validity state of the CPF.

| Name           | Type      |
| :------------- | :-------- |
| `tooShort`     | `boolean` |
| `typeMismatch` | `boolean` |
| `valueMissing` | `boolean` |

---

### hashCode

▸ **hashCode**(): `number`

#### Returns

`number`

#### Implementation of

Evaluable.hashCode

---

### toArray

▸ **toArray**(): `number`[]

Returns the CPF digits in an array.

#### Returns

`number`[]

a new array witht the digits.

---

### toJSON

▸ **toJSON**(): `string`

Serializes the CPF into JSON. Returns a string with all the digits of the
CPF.

#### Returns

`string`

an string with the digits.

---

### toString

▸ **toString**(): `string`

#### Returns

`string`

a string representation of an object.

---

### create

▸ **create**(): [`CPF`]()

Creates new valid CPF instance of random numbers.

#### Returns

[`CPF`]()

a CPF instance.

---

### from

▸ **from**(`formatted`): [`CPF`]()

Creates a CPF instance from an string. The string can be formatted or not.
If not enough digits are found on the string, an incomplete CPF will be
returned.

#### Parameters

| Name        | Type     |
| :---------- | :------- |
| `formatted` | `string` |

#### Returns

[`CPF`]()

a CPF instance.

---

### getCheckDigit

▸ **getCheckDigit**(`digits`, `start?`, `end?`): `number`

Returns the CPF check digit from interval of the given digits.

#### Parameters

| Name     | Type                | Default value   |
| :------- | :------------------ | :-------------- |
| `digits` | readonly `number`[] | `undefined`     |
| `start`  | `number`            | `0`             |
| `end`    | `number`            | `digits.length` |

#### Returns

`number`

the check digit.
