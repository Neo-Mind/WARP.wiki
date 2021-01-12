# Script Writing

## Table of Contents
- [Overview](#overview)
- [Wildcard Support](#wildcard-support)
- [Writing instructions](#writing-instructions)
	- [Instruction Types](#instruction-types)
	- [Specifying Registers](#specifying-registers)
	- [Specifying Pointers](#specifying-pointers)
	- [Specifying Integers](#specifying-integers)
	- [Examples](#examples)
- [Tips & Tricks]

## Overview

All the scripts in WARP are written using **QJS** - an extended version of standard JS (ECMA-262).  
Therefore all the features and mechanisms available for ECMA-262 can be effectively utilized while writing scripts.

The purpose of this Wiki is not to help you learn ECMA-262 (Use Google or YouTube for that), although some mechanisms might be discussed upon later in [Tips & Tricks].

As explained in the [API Reference](API-Reference), the additions come from 2 sources - [Inbuilt](Inbuilt-API) as well as [through Support Scripts](Scripted-API).
The [Inbuilt API](Inbuilt-API) provides access to the exe, the environment where the tool is being run (in a limited fashion) and the tool itself.  
The [Scripted API] builds on top of it to enable more flexible & readable code.

Let us go through some of the features provided by both.

## Wildcard Support

Whenever we write scripts to perform some action in the [Exe](Exe-Object), be it for Patches or Extensions or just some related functions, we need a starting address.  
Often this address is obtained by searching for a specific pattern in the Exe. This pattern could be a text string or some hex code.

To do this we make use of the [query functions from Exe](Exe-Extractors#content-query). In the case of text strings, this is straight forward. 
However for hex codes, it often is the case that some parts of it is fixed while the others can change between different exe dates or versions.

For e.g. we can have patterns like `MOV EDI, <2 byte number starting with 40>`, `PUSH <1 byte even number>`, `ADD EAX, <4 byte negative number>` etc.

To express these, we can make use of wildcards (placeholders to express **match any** in that position).  
There are 2 types of wildcards available :

1. Nibble based (`?`)
   For simple partial matches, we can substitute the character `?` for any nibble in the hex code. For e.g. the pattern `'?0'` will match `00`, `10`, ..., `E0` & `F0` .
   Similarly the pattern `'4?'` will match `40`, `41`, ..., `4E` & `4F`.
   
   So a pattern such as `" 6A ??"` will match all **PUSH** instructions with 1 byte number as argument.  
   Similarly `MOV EDI, <2 byte number starting with 40>` can be written as `" BF ?? 40 00 00"`.
   
2. Bit based (`[.]`)  
   If you can break up the partial matches into nibbles then the above form is helpful. But what if that is not possible.  
   Let's consider the following instructions:
   
   - **ADD EAX, <4 byte negative number>** => it can be written as `" 05 ?? ?? ?? FF"`. But this will ignore lower values like **ADD EAX, -2000000**.
   - **PUSH <1 byte even number>** => this means the LSB is 0 but the rest can be anything, hence not possible with `?`
   
   We can express bitwise matches using the form `'[........]'` where each of the dot (`.`) matches `0` or `1`. All the 8 bits of each byte need to be enclosed with the `[ ]`
   If any of the bits are known then put that value instead of the `.`. Taking our previous examples
   
   - **ADD EAX, <4 byte negative number>** can be written as `" 05 ?? ?? ?? [1.......]"`
   - **PUSH <1 byte even number>** can be written as `" 6A [.......0]"`

Now writing it this way can become cumbersome, so we already have some of the [common patterns](Scripted-API#hex-codes) defined as part of the **Scripted API**.

## Writing Instructions

The [Exe Object](Exe-Object) provided inbuilt supports querying for hex patterns and we can use this to look for instructions.
While this is perfectly fine, it can always be written in a more flexible & readable form by means of the features provided by the [Scripted API].

The backbone of these features are the CPU [instruction generators](Generators) which help you to write the instructions closer in form to their assembly equivalent.  
For e.g. the instruction `MOV EAX, ECX` can be written as `MOV(EAX, ECX)` which will give you the hex code for it, so you don't need to remember them.

This is also helpful if your code changes based on a condition.  
For e.g. you need either `MOV EAX, ECX` or `MOV EAX, EDX` based on some condition then you can quickly write it as `MOV(EAX, <condition> ? ECX : EDX)`.

Now let's look at the various instruction types.

###  Instruction Types

CPU instructions can accept 3 types of arguments.

| Argument Type   | Description |
| :-------------- | :---------- |
| Immediate value | A number or it's equivalent hex string. It's use varies on the instruction. |
| [Register]      | One of the CPU registers. |
| Memory Pointer  | A location in memory and it is expressed within `[ ]` (Check any debugger/disassembler). |

Some instructions only take 1 argument and most of the time all 3 types can be used. However, most of the instructions, take 2 or more arguments (third one would be an immediate value).  
In this scenario, the first argument is the target for the operation being performed, while the second argument is the source.  

When a [Register] is the target, all 3 of the types can serve as the source (depending on whether the instruction allows it).  
When a **Memory Pointer** is the target, then the source can be either Immediate value or a [Register].

Among the [Register]s, the one with index 0 is special (for e.g. `EAX` is special and so is `ST0`).  
Some instructions take up different opcodes when these are involved, but only when paired with either an immediate value or a Memory pointer of the form `[displacement]`.

Now let's have a look at how we can specify the argument types.

### Specifying Registers

All the CPU registers are represented by means of the [Register] class.  
Ofcourse creating objects of these everytime we need them is cumbersome, so all the known CPU registers have already been provided as objects (Click the above link to see more details).

As mentioned earlier, these objects are used with one of the [Generators](Generators). Standalone they are of not much use.

Sometimes you need to specify [Register]s by only using their sizes, because the exact one varies based on which exe date or version you are working on.
In this case use one the respective place holder [Register].

For e.g. to specify `MOV <8 bit reg>, 20` you can use `MOV(R8, 0x20)`.

## Specifying Pointers

Memory Pointers take the general form `[scale * index + base + displacement]`.  
- scale = One of `1`, `2`,`4` or `8`
- index = Main [Register]
- base = Secondary [Register] holding an offset
- displacement = Numeric Offset to be added. In code it can be either Number or equivalent Hex

In code this can written as `[scale, index, base, displacement]` . All the parts are optional, however, atleast 1 should be specified obviously.  
Make sure you keep the order intact.

In addition to this, you might need to explicitly specify the Pointer size, using one of the [PtrSize](PtrSize) objects.

## Specifying Integers

In instructions, Integers come into play in 2 positions - Immediate value or Displacement value.  
In either case, you can specify them as a number itself or you can use their equivalent hex code (Little Endian form).

For e.g. `ADD EAX, 1001` can be written as either `ADD(EAX, 0x1001)` or as `ADD(EAX, '01 10 00 00')`.  
Similarly `LEA ECX, [ECX + 4020]` can be written as either `LEA(ECX, [ECX, 0x4020])` or as `LEA(ECX, [ECX, '20 40 00 00'])`.

This proves helpful when you need to specify partially known values.  
For e.g. `ADD ECX, <negative 1 byte number>` can be written as `ADD(ECX, "[1.......]")`.

### Examples

Now let's see some examples, how these all fit together.

| Instruction in ASM  | Equivalent in code | Comments |
| :------------------ | :----------------- | :------- |
| `MOV ESI, ECX`      | `MOV(ESI, ECX)`    | |
| `MOV EDI, 1000`     | `MOV(EDI, 0x1000)` | |
| `PUSH EBX`          | `PUSH(EBX)`        | |
| `PUSH <16 bit reg>` | `PUSH(R16)`        | |
| `PUSH <32 bit reg>` | `PUSH_R`           | Here we are using a value from the list of pre-defined [Common Instructions](Scripted-API#common-instructions) |
| `INC DWORD PTR DS:[ECX + EAX]` | `INC([ECX, EAX])` | |
| `MOV AL, BYTE PTR DS:[BX + DI + 30]` | `MOV(AL, [BX, DI, 0x30])` | Since `AL` is the target, the size is already known so need to explicitly specify `BYTE_PTR` |
| `CMP BYTE PTR DS:[4*EDX], 1` | `CMP(BYTE_PTR, [4, EDX], 1)` | Immediate value is treated as **DWORD** by default, so we need to specify `BYTE_PTR` here. |
| `MOV WORD PTR DS:[E010E0], FF00` | `MOV(WORD_PTR, [0xE010E0], 0xFF00)` | Similar situation as above. The presence of `WORD_PTR` also adds the [Instruction prefix](IPrefix) required. |
| `MOVZX EBX, AL` | `MOVZX(EBX, AL)` | |

## Tips & Tricks

..to be added.


[Exe]: Exe-Object
[Register]: Register
[Scripted API]: Scripted-API
[Tips & Tricks]: #tips--tricks
