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

### Methods

- [checkValidity](#checkvalidity)
- [equals](#equals)
- [format](#format)
- [hashCode](#hashcode)
- [toArray](#toarray)
- [toJSON](#tojson)
- [toString](#tostring)
- [create](#create)
- [digit](#digit)
- [from](#from)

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

___

### hash

• `Private` `Readonly` **hash**: `number`

___

### Nil

▪ `Static` `Readonly` **Nil**: [CPF](#class-cpf)

An empty instance of CPF.

## Methods

### checkValidity

▸ **checkValidity**(): `boolean`

Check if the CPF is valid. A CPF is valid if they have 11 digits and
the two last digits satisfies the [validation algorithm][CPF]

[CPF]: https://pt.wikipedia.org/wiki/Cadastro_de_pessoas_f%C3%ADsicas#D%C3%ADgitos_verificadores

#### Returns

`boolean`

`true` if the CPF is valid, `false` otherwise.

___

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

___

### format

▸ **format**(): `string`

Formats the CPF in the standard pattern "###.###.###-##".

#### Returns

`string`

a formatted string.

___

### hashCode

▸ **hashCode**(): `number`

#### Returns

`number`

#### Implementation of

Evaluable.hashCode

___

### toArray

▸ **toArray**(): `number`[]

Returns the CPF digits in an array.

#### Returns

`number`[]

a new array witht the digits.

___

### toJSON

▸ **toJSON**(): `string`

Serializes the CPF into JSON. Returns a string with all the digits of the
CPF.

#### Returns

`string`

an string with the digits.

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

a string representation of an object.

___

### create

▸ `Static` **create**(): [CPF](#class-cpf)

Creates new valid CPF instance of random numbers.

#### Returns

[CPF](#class-cpf)

a CPF instance.

___

### digit

▸ `Static` `Private` **digit**(`digits`): `number`

Returns the CPF check digit from the given digits.

#### Parameters

| Name     | Type       |
| :------- | :--------- |
| `digits` | `number`[] |

#### Returns

`number`

the check digit.

___

### from

▸ `Static` **from**(`formatted`): [CPF](#class-cpf)

Creates a CPF instance from an string. The string can be formatted or not.
If not enough digits are found on the string, an incomplete CPF will be
returned.

#### Parameters

| Name        | Type     |
| :---------- | :------- |
| `formatted` | `string` |

#### Returns

[CPF](#class-cpf)

a CPF instance.
