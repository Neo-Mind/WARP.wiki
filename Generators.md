# Generators

For convenience, most of the known CPU instructions have been added as generator functions which create the hex code to use in your Patches & Extensions.

They have been categorized into 3 groups based on the type of registers they deal with - Regular, ST based & XMM based.

Following are the ones available as of now

## Regular

| Instruction      | Accepted argument forms |
| :-------------   | :---------------------- |
| **PUSH**         | **`Imm`**<br>**`Reg`**<br> **`[...]`**   |
| **POP**          | **`Reg`**<br> **`[...]`**  |
| **CALL & JMP**   | `TgtAddr`, `SrcAddr`<br> `Distance (number or hex)` <br> **`Reg`**<br> **`[...]`** |
| **RETN**         | 2 byte **`Imm`**<br> None |
| **ENTER**        | `Size (number)`, `NestLevel (number or hex)` |
| **JO/JNO/JB/JC/JNAE/JNB/JNC/JAE/<br>JE/JZ/JNE/JNZ/JBE/JNA/JNBE/JA/<br>JS/JNS/JP/JPE/JNP/JPO/JL/<br>JNGE/JNL/JGE/JLE/JNG/JNLE/JG** | `TgtAddr`, `SrcAddr`<br> `Distance (number or hex)` |
| **LEA**          | **`Reg`**, **`[...]`** |
| **MOV**          | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`**<br> **`Reg`**, **`Imm`**<br> **`[...]`**, **`Reg`**<br> **`[...]`**, **`Imm`** | 
| **MOVSX/MOVZX**  | **`Reg`**, **`Reg`**<br>**`Reg`**, **`[...]`** |
| **CMOVO/CMOVNO/CMOVB/CMOVC/<br>CMOVNAE/CMOVNB/CMOVNC/CMOVAE/<br>CMOVE/CMOVZ/CMOVNE/CMOVNZ/<br>CMOVBE/CMOVNA/CMOVNBE/CMOVA/<br>CMOVS/CMOVNS/CMOVP/CMOVPE/<br>CMOVNP/CMOVPO/CMOVL/CMOVNGE/<br>CMOVNL/CMOVGE/CMOVLE/CMOVNG/<br>CMOVNLE/CMOVG** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **SETO/SETNO/SETB/SETC/SETNAE/<br>SETNB/SETNC/SETAE/SETE/SETZ/<br>SETNE/SETNZ/SETBE/SETNA/SETNBE/<br>SETA/SETS/SETNS/SETP/SETPE/<br>SETNP/SETPO/SETL/SETNGE/SETNL/<br>SETGE/SETLE/SETNG/SETNLE/SETG** | 8 bit **`Reg`**<br> **`[...]`** |
| **INC/DEC**      | **`Reg`**<br> **`[...]`** |
| **NOT/NEG**      | **`Reg`**<br> **`[...]`** |
| **MUL/DIV/IDIV** | **`Reg`**<br> **`[...]`** |
| **IMUL**         | **`Reg`**<br> **`[...]`**<br> **`Reg`**, **`Reg`**<br> **`Reg`**, **`Reg`**, **`Imm`**<br>**`Reg`**, **`[...]`**<br> **`Reg`**, **`[...]`**, **`Imm`** |
| **ROL/ROR/RCL/RCR/<br>SHL/SHR/SAL/SAR** | **`Reg`**<br> **`Reg`**, **`Imm`**<br> **`[...]`**<br> **`[...]`**, 1<br> **`Reg`**, **`Reg`**<br> **`[...]`**, **`Reg`** |
| **ADD/OR/ADC/SBB/<br>AND/SUB/XOR/CMP** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`**<br> **`Reg`**, **`Imm`**<br> **`[...]`**, **`Reg`**<br> **`[...]`**, **`Imm`** |
| **TEST**         | **`Reg`**<br> **`[...]`**<br> **`Reg`**, **`Reg`**<br>**`Reg`**, **`[...]`**<br> **`[...]`**, **`Reg`** |
| **PUSHAD/POPAD/NOP/<br>CWDE/LEAVE** | None |

There are also multibyte variants of **`NOP`** available as well as a function called **`NOPs`** to generate multi-byte NOP code of any length.

| Name | Equivalent instruction                   |
| ---  | -----------------------------------------|
| NOP2 | `66 NOP`                                 |
| NOP3 | `NOP DWORD PTR DS:[EAX]`                 |
| NOP4 | `NOP DWORD PTR DS:[EAX + 0]`             |
| NOP5 | `NOP DWORD PTR DS:[EAX + EAX + 0]`       |
| NOP6 | `NOP DWORD PTR DS:[AX + AX + 0]`         |
| NOP7 | `NOP DWORD PTR DS:[EAX + 00000000]`      |
| NOP8 | `NOP DWORD PTR DS:[EAX + EAX + 00000000]`|
| NOP9 | `NOP DWORD PTR DS:[AX + AX + 00000000]`  |

## ST based

| Instruction            | Accepted argument forms |
| :--------------------- | :---------------------- |
| **FADD/FMUL/<br>FSUB/FSUBR/FDIV/FDIVR** | **`[...]`**<br> **`Reg`**, **`Reg`** |
| **FCOM/FCOMP** | **`Reg`**<br> **`[...]`** |
| **FLD/FST/FSTP/FLDENV/<br>FLDCW/FSTENV/FSTCW** | **`Reg`**<br> **`[...]`** |
| **FIADD/FIMUL/FICOM/FICOMP/<br>FISUB/FISUBR/FIDIV/FIDIVR** | **`[...]`** |
| **FILD/FISTTP/FIST/FISTP** | **`[...]`** |
| **FCMOVB/FCMOVE/FCMOVBE/FCMOVU** | **`Reg`**, **`Reg`** |
| **FCMOVNB/FCMOVNE/FCMOVNBE/FCMOVNU** | **`Reg`**, **`Reg`** |
| **FADDP/FMULP/FSUBRP/<br>FSUBP/FDIVRP/FDIVP** | **`Reg`**, **`Reg`**<br> None |
| **FFREEP**              | **`Reg`** |
| **FSTSW**               | **`AX`**<br> **`[...]`** |
| **FUCOMI/FUCOMIP**      | **`ST0`**, `ST` **`Reg`** |
| **FNOP/FCHS/FABS/FTST/FXAM** | None |
| **FLD1/FLDL2T/FLDL2E/FLDPI/<br>FLDLG2/FLDLN2/FLDZ** | None |
| **F2XM1/FYL2X/FPTAN/FPATAN/<br>FXTRACT/FPREM1/FDECSTP/FINCSTP** | None |
| **FPREM/FYL2XP1/FSQRT/FSINCOS/<br>FRNDINT/FSCALE/FSIN/FCOS/FUCOMPP** | None |
| **FNENI/FNDISI/FNCLEX/FNINIT/<br>FCLEX/FINIT/FNSETPM/FCOMPP** | None |

## XMM based

| Instruction                       | Accepted argument forms |
| :-----------------------------    | :---------------------- |
| **MOVAPD/MOVAPS/MOVDQA/MOVDQU/<br>MOVD/MOVQ/MOVSS/MOVUPD/MOVUPS** | **`Reg`**, **`[...]`**<br> **`[...]`**, **`Reg`**<br> **`Reg`**, **`Reg`** |
| **MOVLPS/MOVHPS/MOVLPD/MOVHPD**   | **`Reg`**, **`[...]`**<br> **`[...]`**, **`Reg`** |
| **MOVNTPD/MOVNTPS/MOVNTQ/<br>MOVNTDQ/MOVNTSS** | **`[...]`**, **`Reg`** |
| **MOVSLDUP/MOVSHDUP**             | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **UNPCKLPS/UNPCKHPS/<br>PUNPCKLQDQ/PUNPCKHQDQ** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **CVTDQ2PD/CVTDQ2PS/CVTPS2DQ**    | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **CVTPD2PI/CVTPI2PD/CVTPI2PS/<br>CVTPD2PS/CVTPS2PD/CVTPS2PI** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **CVTSI2SS/CVTSS2SI/CVTSS2SD**    | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **CVTTPD2PI/CVTTPD2DQ/CVTTPS2DQ/<br>CVTTPS2PI/CVTTSS2SI** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **UCOMISD/COMISD/UCOMISS/COMISS** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **SQRTPD/SQRTPS/SQRTSS/RSQRTPS/RSQRTSS** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **ANDPD/ANDNPD/ANDPS/ANDNPS**     | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **ORPD/ORPS/XORPD/XORPS**         | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **ADDPD/ADDPS/ADDSS/ADDSUBPD/HADDPD** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **MULPD/MULPS/MULSS/DIVPD/<br>DIVPS/DIVSS/RCPPS/RCPSS** |  **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **SUBPD/SUBPS/SUBSS/HSUBPD**      | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **MINPD/MINPS/MINSS/MAXPD/MAXPS/MAXSS** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **PSHUFD/PSHUFW/PSHUFHW/SHUFPD/SHUFPS** | **`Reg`**, **`Reg`**<br> **`Reg`**, **`[...]`** |
| **UNPCKLPD/UNPCKHPD**             | **`Reg`**, **`[...]`** |

>Legend
>- **`Imm`** = Immediate value (Number or Hex).
>- **`Reg`** = Any [Register](Register) object
>- **`[...]`** = Memory Pointer which takes the generic form \[scale\*reg + reg + displacement\], all parts of which are optional, but atleast 1 should be there.

[Return to Main Page](Scripted-API)