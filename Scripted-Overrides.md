# Scripted Overrides

A handful of functions (as shown below) have been added to Primitive & Array **`prototypes`** to assist in various ways while writing scripts.

The type to which each function belongs is shown within **`< >`**

## Table of Contents

- [Converters](#converters)
	- [toBits](#tobits)
	- [toHex](#tohex)
	- [toIEEE](#toieee)
	- [toInt](#toint)
	- [toAscii](#toascii)
	- [le2be](#le2be)
	- [findAs](#findas)
- [Transformers](#transformers)
	- [remove](#remove)
	- [replaceAt](#replaceat)
	- [insertAt](#insertat)
	- [appendAsHex](#appendashex)
- [Testers](#testers)
	- [isEmpty](#isempty)
	- [isRegPtr](#isregptr)
	- [isDispPtr](#Isdispptr)
	- [isHex](#ishex)
- [Calculators](#calculators)
	- [byteCount](#bytecount)
- [Utilities](#utilities)
	- [last](#last)
	- [take_if](#take_if)

<br>

## Converters

### toBits

Converts the integer to a bit string and returns the result.

*Syntax:*
```
<number>.toBits([count])
```

| Argument    | Description |
| --------    | ----------- |
| **`count`** | Optional no. of bits required in the string.<br> The default as well as maximum value is `32`. |

<br>

>***Returns:** the equivalent bit string*

<br>

### toHex

Converts the value provided to equivalent hex string. There are 2 forms of it based on the type of value being converted.

*Syntax 1 (for integer):*
```javascript
<number>.toHex([bigEndian])
<number>.toHex(count, [bigEndian])
```

| Argument    | Description |
| --------    | ----------- |
| **`count`** | Optional no. of bytes required in the string.<br> The default as well as maximum value is `4`. |
| **`bigEndian`** | Optional boolean to indicate whether the result should be in Big Endian form or not.<br> Default is `false` |

<br>

*Syntax 2 (for ASCII string):*
```javascript
<string>.toHex()
```

<br>

>***Returns:** the equivalent hex string*

<br>

### toIEEE

Converts the floating point number to equivalent IEEE format hex string.

*Syntax:*
```javascript
<number>.toIEEE([bigEndian])
```

| Argument | Description |
| -------- | ----------- |
| **`bigEndian`** | Optional boolean to indicate whether the result should be in Big Endian form or not.<br> Default is `false` |

<br>

>***Returns:** the equivalent hex string*

<br>

### toInt

Converts the provided (little endian) hex string to equivalent integer.

*Syntax:*
```javascript
<string>.toInt([signed])
<string>.toInt(count, [signed])
```

| Argument    | Description |
| --------    | ----------- |
| **`count`** | Optional no. of bytes expected in the integer. More relevant for signed integers.<br> The default as well as maximum value is `4`. |
| **`signed`** | Optional boolean to indicate whether the result should be signed (`true`) or unsigned (`false`).<br> Default is `true`. |

<br>

>***Returns:** the equivalent integer*

<br>

### toAscii

Converts the provided hex string to equivalent ascii string.

*Syntax:*
```javascript
<string>.toAscii()
```

>***Returns:** the equivalent ascii text string*

<br>

### le2be

Converts the provided **Little Endian** hex string to it's equivalent **Big Endian** form. All the spaces will get removed as well.

*Syntax:*
```javascript
<string>.le2be()
```

>***Returns:** the equivalent big endian hex string*

<br>

### findAs

Extended version of `find` function of an `Array` to return a custom value related to the matched element (instead of the element itself).

*Syntax:*
```javascript
<array>.findAs( (element, [index], [arr]) =>
{
});
```

>***Returns:** The 'truthy' value returned by the argument function OR `undefined`*

For Example:

```javascript
[42, 15, 36, 40].findAs( val => 
{
	if (val % 5 === 0)
		return val + 10;
})
```
this will return `15 + 10` i.e. `25`.

<br>

## Transformers

These functions returns an altered form of the original value as the result i.e. it 'transforms' the source.

This is needed since the original cannot be modified from within member functions.

### remove

Used to remove specific substring from the source string and return the result.

*Syntax:*
```javascript
<string>.remove(substring)
```

>***Returns:** the updated string*

<br>

### replaceAt

Used to replace a specific portion of a string with a new one and return the result.

*Syntax:*
```javascript
<string>.replaceAt(index, newstr, [len])
```

| Argument    | Description |
| --------    | ----------- |
| **`index`** | The position where the replacement needs to happen |
| **`newstr`** | The replacement string. |
| **`len`** | Optional length/count of characters to be replaced.<br> If omitted or negative, **`len`** will be the replacement string's length. )

<br>

>***Returns:** the updated string*

<br>

### insertAt

Complementary to [insertAt](#insertAt), this one inserts a new string at the specified position and return the result.

*Syntax:*
```javascript
<string>.insertAt(index, newstr)
```

| Argument    | Description |
| --------    | ----------- |
| **`index`** | The position where the insertion needs to happen |
| **`newstr`** | The insertion string. |

<br>

>***Returns:** the updated string*

<br>

### appendAsHex

Appends the provided value as a hex string to the source and return the result.

If the value is a number, then it is converted to hex first.

*Syntax*
```javascript
<string>.appendAsHex(value, [bytecount], [bigEndian])
```

| Argument    | Description |
| --------    | ----------- |
| **`value`** | The value to be appended. Can be either a nunber or a hex string. |
| **`bytecount`** | Optional byte count used for conversion when **`value`** is a number. |
| **`bigEndian`** | Optional boolean to indicate we need Big Endian or Little Endian.<br> Used only when **value`** is a number. |

<br>

>***Returns:** the updated string*

<br>

## Testers

### isEmpty

Override for Arrays & Strings to check for no content inside. Essentially it compares the `length` property with `0` in both cases.

*Syntax 1 (for Strings):*
```javascript
<string>.isEmpty()
```

*Syntax 2 (for Arrays):*
```javascript
<array>.isEmpty()
```

>***Returns:** `true` or `false`*

<br>

### isRegPtr

Checks whether the array is of the form [[Register object](Register)]. For e.g. `[EAX]`

*Syntax:*
```javascript
<array>.isRegPtr()
```

>***Returns:** `true` or `false`*

<br>

### isDispPtr

Checks whether the array is of the form [<offset>], where the offset can be a number or hex string.
For e.g. `[0x402000]` OR `["?? ?? 01 00"]`

*Syntax:*
```javascript
<array>.isDispPtr()
```

>***Returns:** `true` or `false`*

<br>

### isHex

Checks whether the string contains only valid hex characters (including supported wildcard characters).

*Syntax:*
```javascript
<string>.isHex()
```
>***Returns:** `true` or `false`*

<br>

## Calculators

### byteCount

Override for Arrays & Strings to calculate the total byte count of all it's components. Only hex strings will be considered in both cases.

*Syntax 1 (for hex string):*
```javascript
<string>.byteCount()
```

*Syntax 2 (for array of hex strings)*
```javascript
<array>.byteCount()
```

<br>

>***Returns:** the calculated byte count.*

<br>

## Utilities

### last
Retrieves the last value of the array.

*Syntax:*
```javascript
<array>.last()
```

>***Returns:** the retrieved value*

<br>

### take_if

Tests for the type of value at index `0` in the array and shifts it out of the array if it matches.

*Syntax:*
```javascript
<array>.take_if(typeName, defVal)
```

| Argument    | Description |
| --------    | ----------- |
| **`typeName`** | The type string to look for. For e.g. `'boolean'`  |
| **`defVal`** | The default value to return, when the test fails. |

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)
