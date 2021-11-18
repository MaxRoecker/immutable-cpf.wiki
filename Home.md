# Class: CPF

An immutable class to represent CPF documents.

## Implements

- `Evaluable`

## Table of contents

### Constructors

- [constructor](#constructor)

### Properties

- [digits](#digits)
- [hash](#hash)
- [Nil](#nil)
- [seed](#seed)

### Accessors

- [size](#size)

### Methods

- [[Symbol.iterator]](#[symbol.iterator])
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

• **new CPF**(`digits`)

Creates a new immutable instance of CPF.

#### Parameters

| Name     | Type                | Description           |
| :------- | :------------------ | :-------------------- |
| `digits` | `Iterable`<number\> | The digits of the CPF |

## Properties

### digits

• `Private` `Readonly` **digits**: `number`[]

---

### hash

• `Private` `Readonly` **hash**: `number`

---

### Nil

▪ `Static` `Readonly` **Nil**: [CPF](#class-cpf)

An empty instance of CPF.

---

### seed

▪ `Static` **seed**: `number`

A seed for the hashing algorithm

## Accessors

### size

• `get` **size**(): `number`

The number of digits in the CPF.

#### Returns

`number`

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Generator`<number, void, void\>

Iterates over the digits of the CPF.

#### Returns

`Generator`<number, void, void\>

---

### checkValidity

▸ **checkValidity**(): `boolean`

Check if the CPF is valid. A CPF is valid if they have 11 digits and the two
last digits satisfies the [validation algorithm][cpf].

[cpf]: https://pt.wikipedia.org/wiki/Cadastro_de_pessoas_f%C3%ADsicas#D%C3%ADgitos_verificadores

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

Returns an object that represents the state of validity of the CPF, with the
following properties:

- `valueMissing`: true if the count of CPF digits is zero;
- `tooShort`: true if the count of CPF digits between, inclusively, one and ten;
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

Serializes the CPF into JSON. Returns a string with all the digits of the CPF.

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

▸ `Static` **create**(): [CPF](#class-cpf)

Creates new valid CPF instance of random numbers.

#### Returns

[CPF](#class-cpf)

a CPF instance.

---

### from

▸ `Static` **from**(`formatted`): [CPF](#class-cpf)

Creates a CPF instance from an string. The string can be formatted or not. If
not enough digits are found on the string, an incomplete CPF will be returned.

#### Parameters

| Name        | Type     |
| :---------- | :------- |
| `formatted` | `string` |

#### Returns

[CPF](#class-cpf)

a CPF instance.

---

### getCheckDigit

▸ `Static` **getCheckDigit**(`digits`, `start?`, `end?`): `number`

Returns the CPF check digit from interval of the given digits.

#### Parameters

| Name     | Type                | Default value |
| :------- | :------------------ | :------------ |
| `digits` | readonly `number`[] | `undefined`   |
| `start`  | `number`            | 0             |
| `end`    | `number`            | `undefined`   |

#### Returns

`number`

the check digit.
