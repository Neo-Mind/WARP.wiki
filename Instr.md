# Instr

**Instr** class is the representation of a CPU instruction.

## Table of Contents

- [Constructors](#constructors)
	- [FromAddr](#fromaddr)
	- [FromParts](#fromparts)
- [Properties](#properties)
- [Testers](#testers)
	- [needModRM](#needmodrm)
	- [isReversed](#isreversed)
	- [hasAddrOvrd](#hasaddrovrd)
	- [hasOperOvrd](#hasoperovrd)
- [Calculators](#calculators)
	- [calcImmSize](#calcimmsize)
	- [calcTgtAddr](#calctgtaddr)
	- [getNext](#getnext)
- [Modifiers](#modifiers)
	- [moveToNext](#movetonext)
	- [addPrefix](#addprefix)
	- [addOpCode](#addopcode)
- [Overrides](#overrides)
	- [toString](#tostring)

<br>

## Constructors

While you can use the `new` keyword to create instances of this class. It is not advisable since it is a little tedious.
Instead the following 2 functions have been provided to work as 'constructors'.

<br>

### <u>FromAddr</u>

This is the more commonly used function in scripts. It extracts the instruction at the specified address in the [Exe].

*Syntax:*
```javascript
Instr.FromAddr(addr, [reflect])
Instr.FromAddr(addr, addrType, [reflect])
Instr.FromAddr(addr, result, [reflect])
Instr.FromAddr(addr, addrType, result, [reflect])
```

| Argument       | Description |
| --------       | ----------- |
| **`addr`**     | The address to extract from |
| **`addrType`** | Optional [AddrType](Inbuilt-API#AddrType) of the address specified.<br> If omitted, it is considered to be the **`PHYSICAL`** address. |
| **`result`**   | Optional holder for the resulting **Instr** object.<br> This is useful if you wish to alter an existing object instead of creating a new one. |
| **`reflect`**  | Optional boolean indicating whether changes from patches need to be 'reflected'.<br> If omitted, reflection is not done. |

<br>

### <u>FromParts</u>

This is mostly used internally by the [Instruction generators]. It constructs the object using specific data as described below.

*Syntax:*
```javascript
Instr.FromParts(data, code, oper)
```

| Argument   | Description |
| --------   | ----------- |
| **`data`** | An **OpData** object describing the various arguments & prefixes used in the instruction. |
| **`code`** | The opcode or list of opcodes (for multi-byte opcode instruction). |
| **`oper`** | The operation number (only needed for certain instructions. |

<br>

## Properties

| Property name | Description |
| ------------- | ----------- |
| **`Addr`**    | The [Exe] address from where this instruction was extracted.<br> Set to -1 if created **`FromParts`**. |
| **`Prefixes`** | List of prefix bytes. |
| **`Codes`**   | List of opcode bytes. |
| **`MRM`**     | The extracted/calculated [ModRM] object. |
| **`SIB`**     | The extracted/calculated [SIBase] object. |
| **`Disp`**    | The displacement value used for any memory pointers. It can be `undefined`. |
| **`BC_Disp`** | The byte count of the displacement. The default is 0 for no displacement. |
| **`Immd`**    | The immediate value used. It can be `undefined`. |
| **`BC_Immd`** | The byte count of the immediate value. The default is 0 for no immediates. |
| **`SegNum`**  | Segment number for FAR type instructions. It can be `undefined`. |
| **`NestLvl`** | Nesting level used for ENTER instruction. It can be `undefined`. |
| **`Size`**    | The total size of the instruction in bytes. |
| **`NextAddr`** | The address for the next instruction. Only becomes valid if **`Addr`** is valid. |

<br>

## Testers

These functions check for some aspects of the object.

### <u>needModRM</u>

Checks if the instruction requires a [ModRM] object.

*Syntax:*
```javascript
<obj>.needModRM()
```
<br>

>***Result:** `true` or `false`*

<br>

### <u>isReversed</u>

Checks if the instruction has to reverse its argument order.

*Syntax:*
```javascript
<obj>.isReversed()
```
<br>

>***Result:** `true` or `false`*

<br>

### <u>hasAddrOvrd</u>

Checks if the instruction has an address override prefix ([AD16](IPrefix#available-prefixes))

*Syntax:*
```javascript
<obj>.hasAddrOvrd()
```

<br>

>***Result:** `true` or `false`*

<br>

### <u>hasOperOvrd</u>

Checks if the instruction has an operand override prefix ([OPCH](IPrefix#available-prefixes)).

*Syntax:*
```javascript
<obj>.hasOperOvrd()
```

<br>

>***Result:** `true` or `false`*

<br>

## Calculators

### <u>calcImmSize</u>

Calculates the size of immediate value expected. **`BC_Immd`** property is set to the calculated value.

*Syntax:*
```javascript
<obj>.calcImmSize()
```

<br>

>***Result:** the calculated size*

<br>

### <u>calcTgtAddr</u>

Calculates the target [VIRTUAL](Inbuilt-API#AddrType) address (assuming the instruction is a direct CALL or one of the Jumps).

*Syntax:*
```javascript
<obj>.calcTgtAddr()
```

<br>

>***Result:** the calculated address*

<br>

### <u>getNext</u>

Extracts the instruction from an address relative to the **`NextAddr`** and returns it's **`Instr`** object.

*Syntax:*
```javascript
<obj>.getNext([offset])
```

| Argument     | Description |
| ------------ | ----------- |
| **`offset`** | The offset relative to the **`NextAddr`** from where we need to extract.<br> If omitted, offset is considered 0 i.e. the very next instruction is extracted. |

<br>

>***Returns:** the extracted `Instr` object*

<br>

## Modifiers

These functions modify the members of the **Instr** object being used.

### <u>moveToNext</u>

It works identical to [getNext](#getnext), but the current **Instr** object is updated instead.

*Syntax:*
```javascript
<obj>.moveToNext([offset])
```

| Argument     | Description |
| ------------ | ----------- |
| **`offset`** | The offset relative to the **`NextAddr`** from where we need to extract.<br> If omitted, offset is considered 0 i.e. the very next instruction is extracted. |

<br>

>***Returns:** the updated `Instr` object itself*

<br>

### <u>addPrefix</u>

Adds an instruction prefix to the **Instr** object. If an array of values are specified, then the entire prefix set is replaced.

*Syntax:*
```javascript
<obj>.addPrefix(p)
```

| Argument | Description |
| -------- | ----------- |
| **`p`**  | Either the [IPrefix] object, it's underlying value or an array of prefixes. |

<br>

>***Returns:** the updated `Instr` object itself*

<br>

### <u>addOpCode</u>

Adds the opcode byte(s) to the **Instr** object. If an array of opcodes are specified, then the entire opcode set is replaced.

*Syntax:*
```javascript
<obj>.addOpCode(o)
```

| Argument | Description |
| -------- | ----------- |
| **`o`**  | The opcode byte or an array of opcodes. |

<br>

>***Returns:** the updated `Instr` object itself*

<br>

## Overrides

### <u>toString</u>

Override of the `toString` function to construct the hex equivalent of the **Instr** object.

Usage of the object in a string context will automatically invoke this function. (For e.g. while constructing new code to be inserted.)

*Syntax:*
```javascript
<obj>.toString()
```

<br>

>***Returns:** the hex equivalent*

<br>

[**Return to top**](#table-of-contents)

<br>

## Further reading

- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)

[Exe]: Exe-Object
[IPrefix]: IPrefix
[ModRM]: ModRM
[SIBase]: SIBase