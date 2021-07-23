# Instruction Generators

## Table of Contents
- [Introduction](#introduction)
- [Functions](#functions)
	- [Regular](#regular)
	- [ST based](#st-based)
	- [XMM based](#xmm-based)
- [Strings](#strings)
	- [Regular](#regular-2)
	- [NOP variants](#nop-variants)
	- [ST based](#st-based-2)

<br>

## Introduction

Everywhere when we deal with hex string it is often intended to be a sequence of ASM instructions.

While it is perfectly fine to write them directly as hex, it often becomes tedious to remember the opcodes, mod r/m bytes, sib bytes and so forth.

To ease the process, most of the known CPU instructions have been added as 'generator' functions & strings by means of the support scripts.

The functions make use of the [Instr] class along with objects of the other scripted classes to create the equivalent hex string of each instruction.

<br>

## Functions

Based on the type of [Registers](Register) being dealt with there are 3 categories of generator functions.

>Legend used
>- **`Imm`** = Immediate value (Number or Hex).
>- **`Reg`** = Any [Register](Register) object
>- **`[...]`** = Memory Pointer which takes the generic form \[scale\*reg + reg + displacement\], all parts of which are optional, but atleast 1 should be there.

<br>

### <u>Regular</u>

| Instruction      | Accepted argument forms |
| :-------------   | :---------------------- |
| **`PUSH`**         | **`Imm`**<br>**`Reg`**<br> **`[...]`**   |
| **`POP`**          | **`Reg`**<br> **`[...]`**  |
| **`CALL/JMP`**   | `TgtAddr`, `SrcAddr`<br> `Distance (number or hex)` <br> **`Reg`**<br> **`[...]`** |
| **`RETN`**         | 2 byte **`Imm`**<br> None |
| **`ENTER`**        | `Size (number)`, `NestLevel (number or hex)` |
| **`JO/JNO/JB/JC/JNAE/JNB/JNC/JAE/`<br>`JE/JZ/JNE/JNZ/JBE/JNA/JNBE/JA/`<br>`JS/JNS/JP/JPE/JNP/JPO/JL/`<br>`JNGE/JNL/JGE/JLE/JNG/JNLE/JG`** | `TgtAddr`, `SrcAddr`<br> `Distance (number or hex)` |
| **`LEA`**          | **`Reg`**, **`[...]`** |
| **`MOV`**          | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`**<br> **`Reg`**, **`Imm`**<br> **`[...]`**, **`Reg`**<br> **`[...]`**, **`Imm`** |
| **`MOVSX/MOVZX`**  | **`Reg`**, **`Reg`**<br>**`Reg`**, **`[...]`** |
| **`CMOVO/CMOVNO/CMOVB/CMOVC/`<br>`CMOVNAE/CMOVNB/CMOVNC/CMOVAE/`<br>`CMOVE/CMOVZ/CMOVNE/CMOVNZ/`<br>`CMOVBE/CMOVNA/CMOVNBE/CMOVA/`<br>`CMOVS/CMOVNS/CMOVP/CMOVPE/`<br>`CMOVNP/CMOVPO/CMOVL/CMOVNGE/`<br>`CMOVNL/CMOVGE/CMOVLE/CMOVNG/<br>CMOVNLE/CMOVG`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`SETO/SETNO/SETB/SETC/SETNAE/`<br>`SETNB/SETNC/SETAE/SETE/SETZ/`<br>`SETNE/SETNZ/SETBE/SETNA/SETNBE/`<br>`SETA/SETS/SETNS/SETP/SETPE/`<br>`SETNP/SETPO/SETL/SETNGE/SETNL/`<br>`SETGE/SETLE/SETNG/SETNLE/SETG`** | 8 bit **`Reg`**<br> **`[...]`** |
| **`INC/DEC`**      | **`Reg`**<br> **`[...]`** |
| **`NOT/NEG`**      | **`Reg`**<br> **`[...]`** |
| **`MUL/DIV/IDIV`** | **`Reg`**<br> **`[...]`** |
| **`IMUL`**         | **`Reg`**<br> **`[...]`**<br> **`Reg`**, **`Reg`**<br> **`Reg`**, **`Reg`**, **`Imm`**<br>**`Reg`**, **`[...]`**<br> **`Reg`**, **`[...]`**, **`Imm`** |
| **`ROL/ROR/RCL/RCR/`<br>`SHL/SHR/SAL/SAR`** | **`Reg`**<br> **`Reg`**, **`Imm`**<br> **`[...]`**<br> **`[...]`**, 1<br> **`Reg`**, **`Reg`**<br> **`[...]`**, **`Reg`** |
| **`ADD/OR/ADC/SBB/`<br>`AND/SUB/XOR/CMP`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`**<br> **`Reg`**, **`Imm`**<br> **`[...]`**, **`Reg`**<br> **`[...]`**, **`Imm`** |
| **`TEST`**         | **`Reg`**<br> **`[...]`**<br> **`Reg`**, **`Reg`**<br>**`Reg`**, **`[...]`**<br> **`[...]`**, **`Reg`** |

There is also a **`NOPs`** function available for generating a sequence of [multi-byte NOPs](#nop-variants).

*Syntax:*
```javascript
NOPs(count)
```

<br>

### <u>ST based</u>

| Instruction            | Accepted argument forms |
| :--------------------- | :---------------------- |
| **`FADD/FMUL/`<br>`FSUB/FSUBR/FDIV/FDIVR`** | **`[...]`**<br> **`Reg`**, **`Reg`** |
| **`FCOM/FCOMP`** | **`Reg`**<br> **`[...]`** |
| **`FLD/FST/FSTP/FLDENV/`<br>`FLDCW/FSTENV/FSTCW`** | **`Reg`**<br> **`[...]`** |
| **`FIADD/FIMUL/FICOM/FICOMP/`<br>`FISUB/FISUBR/FIDIV/FIDIVR`** | **`[...]`** |
| **`FILD/FISTTP/FIST/FISTP`** | **`[...]`** |
| **`FCMOVB/FCMOVE/FCMOVBE/FCMOVU`** | **`Reg`**, **`Reg`** |
| **`FCMOVNB/FCMOVNE/FCMOVNBE/FCMOVNU`** | **`Reg`**, **`Reg`** |
| **`FADDP/FMULP/FSUBRP/`<br>`FSUBP/FDIVRP/FDIVP`** | **`Reg`**, **`Reg`**<br> None |
| **`FFREEP`**              | **`Reg`** |
| **`FSTSW`**               | **`AX`**<br> **`[...]`** |
| **`FUCOMI/FUCOMIP`**      | **`ST0`**, `ST` **`Reg`** |

<br>

### <u>XMM based

| Instruction                       | Accepted argument forms |
| :-----------------------------    | :---------------------- |
| **`MOVAPD/MOVAPS/MOVDQA/MOVDQU/`<br>`MOVD/MOVQ/MOVSS/MOVUPD/MOVUPS`** | **`Reg`**, **`[...]`**<br> **`[...]`**, **`Reg`**<br> **`Reg`**, **`Reg`** |
| **`MOVLPS/MOVHPS/MOVLPD/MOVHPD`**   | **`Reg`**, **`[...]`**<br> **`[...]`**, **`Reg`** |
| **`MOVNTPD/MOVNTPS/MOVNTQ/`<br>`MOVNTDQ/MOVNTSS`** | **`[...]`**, **`Reg`** |
| **`MOVSLDUP/MOVSHDUP`**             | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`UNPCKLPS/UNPCKHPS/`<br>`PUNPCKLQDQ/PUNPCKHQDQ`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`CVTDQ2PD/CVTDQ2PS/CVTPS2DQ`**    | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`CVTPD2PI/CVTPI2PD/CVTPI2PS/`<br>`CVTPD2PS/CVTPS2PD/CVTPS2PI`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`CVTSI2SS/CVTSS2SI/CVTSS2SD`**    | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`CVTTPD2PI/CVTTPD2DQ/CVTTPS2DQ/`<br>`CVTTPS2PI/CVTTSS2SI`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`UCOMISD/COMISD/UCOMISS/COMISS`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`SQRTPD/SQRTPS/SQRTSS/RSQRTPS/RSQRTSS`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`ANDPD/ANDNPD/ANDPS/ANDNPS`**     | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`ORPD/ORPS/XORPD/XORPS`**         | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`ADDPD/ADDPS/ADDSS/ADDSUBPD/HADDPD`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`MULPD/MULPS/MULSS/DIVPD/`<br>`DIVPS/DIVSS/RCPPS/RCPSS`** |  **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`SUBPD/SUBPS/SUBSS/HSUBPD`**      | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`MINPD/MINPS/MINSS/MAXPD/MAXPS/MAXSS`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`PSHUFD/PSHUFW/PSHUFHW/SHUFPD/SHUFPS`** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **`UNPCKLPD/UNPCKHPD`**             | **`Reg`**, **`[...]`** |

<br>

## Strings
Some of the CPU instructions work standalone i.e. they do not take any arguments and as a result only have just opcodes.

For these it made better sense to just keep them as global variables containing the opcode hex.

### <u>Regular</u>

| Name         | Hex code |
| :---------   | :------- |
| **`PUSHAD`** | ` 60` |
| **`POPAD`**  | ` 61` |
| **`NOP`**    | ` 90` |
| **`CWDE`**   | ` 98` |
| **`CDQ`**    | ` 99` |
| **`LEAVE`**  | ` C9` |
| **`INT3`**   | ` CC` |

<br>

### <u>`NOP` variants</u>

In addition to **NOP**, There are also multi-byte NOPs available as strings as well.

| Name        | Actual instruction | Hex code |
| :---------- | :----------------- | :------- |
| **`NOP2`**  | `NOP` with address override                        | ` 66 90` |
| **`NOP3`**  | `NOP DWORD PTR [EAX]`                              | ` 0F 1F 00` |
| **`NOP4`**  | `NOP DWORD PTR [EAX + 0]`                          | ` 0F 1F 40 00` |
| **`NOP5`**  | `NOP DWORD PTR [EAX + EAX + 0]`                    | ` 0F 1F 44 00 00` |
| **`NOP6`**  | `NOP DWORD PTR [AX + AX + 0]`                      | ` 66 0F 1F 44 00 00` |
| **`NOP7`**  | `NOP DWORD PTR [EAX + 0]` where 0 is 4 bytes long  | ` 0F 1F 80 00 00 00 00` |
| **`NOP8`**  | `NOP DWORD PTR [EAX + EAX + 0]` where 0 is 4 bytes long  | ` 0F 1F 84 00 00 00 00 00` |
| **`NOP9`**  | `NOP DWORD PTR [AX + AX + 0]` where 0 is 4 bytes long    | ` 66 0F 1F 84 00 00 00 00 00` |

<br>

### <u>ST based</u>

| Name          | Hex code |
| :----------   | :------- |
| **`FNOP`**    | ` D9 D0` |
| **`FCHS`**    | ` D9 E0` |
| **`FABS`**    | ` D9 E1` |
| **`FTST`**    | ` D9 E4` |
| **`FXAM`**    | ` D9 E5` |
| **`FLD1`**    | ` D9 E8` |
| **`FLDL2T`**  | ` D9 E9` |
| **`FLDL2E`**  | ` D9 EA` |
| **`FLDPI`**   | ` D9 EB` |
| **`FLDLG2`**  | ` D9 EC` |
| **`FLDLN2`**  | ` D9 ED` |
| **`FLDZ`**    | ` D9 EE` |
| **`F2XM1`**   | ` D9 F0` |
| **`FYL2X`**   | ` D9 F1` |
| **`FPTAN`**   | ` D9 F2` |
| **`FPATAN`**  | ` D9 F3` |
| **`FXTRACT`** | ` D9 F4` |
| **`FPREM1`**  | ` D9 F5` |
| **`FDECSTP`** | ` D9 F6` |
| **`FINCSTP`** | ` D9 F7` |
| **`FPREM`**   | ` D9 F8` |
| **`FYL2XP1`** | ` D9 F9` |
| **`FSQRT`**   | ` D9 FA` |
| **`FSINCOS`** | ` D9 FB` |
| **`FRNDINT`** | ` D9 FC` |
| **`FSCALE`**  | ` D9 FD` |
| **`FSIN`**    | ` D9 FE` |
| **`FCOS`**    | ` D9 FF` |
| **`FUCOMPP`** | ` DA E9` |
| **`FNENI`**   | ` DB E0` |
| **`FNDISI`**  | ` DB E1` |
| **`FNCLEX`**  | ` DB E2` |
| **`FNINIT`**  | ` DB E3` |
| **`FCLEX`**   | ` 9B DB E2` |
| **`FINIT`**   | ` 9B DB E3` |
| **`FNSETPM`** | ` DB E4` |
| **`FCOMPP`**  | ` DE D9` |

<br>

[**Return to Top**](#table-of-contents)

<br>

## Further Reading

- [Inbuilt API](Inbuilt-API)
- [Scripted API](Scripted-API)
- [Writing scripts](Writing-Scripts)