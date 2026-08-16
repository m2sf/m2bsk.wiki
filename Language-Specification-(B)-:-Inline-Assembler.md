# Inline Assembler #

Built-in module `ASSEMBLER` provides a target dependent inline assembler facility. Its provision is **optional**.

## ASSEMBLER ##

```Modula-2
INTERFACE MODULE ASSEMBLER; (* OPTIONAL *)
(* This module provides access to CPU registers and a raw machine code
 * inline facility. Use of this module is unsafe and non−portable. *)
CONST ARCH = <string constant with architecture name>;
TYPE REGISTER = <target architecture dependent enumeration type>;
(* Type REGISTER is a target architecture dependent enumeration
   with mnemonics for the target architecture’s registers. *)
(* Access to CPU registers *)
PROCEDURE SETREG( r : REGISTER; value : <ValueType> ) <*INLINE*>;
(* Copies <value> to register <r> where <value> may be of any type
   as long as TSIZE(ValueType) does not exceed the bitwidth of <r>. *)
PROCEDURE GETREG( r : REGISTER; VAR value : <ValueType> ) <*INLINE*>;
(* Copies the contents of <r> to <value> where <value> may be of any
type as long as the bitwidth of <r> does not exceed TSIZE(ValueType). *)
(* Raw machine code inline facility *)
PROCEDURE CODE( <arglist> ) <*INLINE*>;
(* Inserts the raw machine code represented by <arglist>. Its EBNF is:
 *   arglist := code ( ’,’ code )∗ ;
 *   code := <any constant expression of type [0..255] OF CARDINAL> ;
 * A compile time error occurs if any argument value is out of range. *)
PROCEDURE CLOBBERED( <arglist> : ARGLIST OF REGISTER );
(* Tells the compiler which registers were clobbered. *)
END ASSEMBLER.
```
Procedures of module `ASSEMBLER` may not be assigned nor passed as arguments to any procedure, function or macro.

## AMD64 ##

```Modula-2
CONST ARCH = "amd64";
TYPE REGISTER = ( rax, rbx, rcx, rdx, rsi, rdi, rsp, rbp, r8, r9, r10, r11, r12, r13, r14, r15, rip, rflags 
  xmm0, xmm1, xmm2, xmm3, xmm4, xmm5, xmm6, xmm7, xmm8, xmm9, xmm10, xmm11, xmm12, xmm13, xmm14, xmm15,
  ymm0, ymm1, ymm2, ymm3, ymm4, ymm5, ymm6, ymm7, ymm8, ymm9, ymm10, ymm11, ymm12, ymm13, ymm14, ymm15 );
```

## ARM64 ###

```Modula-2
CONST ARCH = "arm64";
TYPE REGISTER = ( x0, x1, x2, x3, x4, x5, x6, x7, x8, x9, x10, x11, x12, x13, x14, x15,
  x16, x17, x18, x19, x20, x21, x22 x23, x24, x25, x26, x27, x28, 29, x30, sp, xzr,
  d0, d1, d2, d3, d4, d5, d6, d7, d8, d9, d10, d11, d12, d13, d14, d15,
  d16, d17, d18, d19, d20, d21, d22, d23, d24, d25, d26, d27, d28, d29, d30, d31,
  q0, q1, q2, q3, q4, q5, q6, q7, q8, q9, q10, q11, q12, q13, q14, q15,
  q16, q17, q18, q19, q20, q21, q22, q23, q24, q25, q26, q27, q28, q29, q30, q31 );
```

## Atmel AVR ##

```Modula-2
CONST ARCH = "avr";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, x, y, z, rampx, rampy, rampz, rampd, eind );
```

## Intel MCS-51 (aka 8051) ##

```Modula-2
CONST ARCH = "i8051";
TYPE REGISTER = ( a, b, r0, r1, r2, r3, r4, r6, r7, dp, sp, psw );
```

## Intel IA-32 (aka x86) ##

```Modula-2
CONST ARCH = "x86";
TYPE REGISTER = ( ah, al, bh, bl, ch, cl, dh, dl, ax, bx, cx, dx, eax, ebx, ecx, edx, cs, ds, es, fs, gs,
  ss, di, si, bp, sp, ip, edi, esi, ebp, esp, eip, eflags, xmm0, xmm1, xmm2, xmm3, xmm4, xmm5, xmm6, xmm7,
  xmm8, xmm9, xmm10, xmm11, xmm12, xmm13, xmm14, xmm15, ymm0, ymm1, ymm2, ymm3, ymm4, ymm5, ymm6, ymm7,
  ymm8, ymm9, ymm10, ymm11, ymm12, ymm13, ymm14, ymm15 );
```

## LatticeMico32 ##

```Modula-2
CONST ARCH = "lm32";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, gp, fp, sp, ra, ea, ba, pc, ie, im, ip, icc,
  dcc, cc, cfg, eba );
```


## Xilinx MicroBlaze ##

```Modula-2
CONST ARCH = "microblaze";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, pc, msr, ear, esr, btr, fsr, edr, pid, zpr,
  tlblo, tlbhi, tlbx, tlbsx, pvr0, pvr1, pvr2, pvr3, pvr4, pvr5, pvr6, pvr7, pvr8, pvr9, pvr10, pvr11 );
```


## MIPS ##

```Modula-2
CONST ARCH = "mips";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, zero, at, v0, v1, a0, a1, a2, a3, t0, t1, t2,
  t3, t4, t5, t6, t7, s0, s1, s2, s3, s4, s5, s6, s7, t8, t9, k0, k1, gp, sp, fp, ra, s8 );
```

## Motorola M68K and ColdFire ##

```Modula-2
CONST ARCH = "m68k";
TYPE REGISTER = ( d0, d1, d2, d3, d4, d5, d6, d7, a0, a1, a2, a3, a4, a5, a6, a7, a7tick,
  sp, usp, ssp, pc, ccr );
```

## Texas Instruments MSP430 ##

```Modula-2
CONST ARCH = "msp430";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15 );
```

## Altera Nios II ##

```Modula-2
CONST ARCH = "nios2";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, zero, at, et, bt, gp, sp, fp, ea, ba, ra );
```

## IBM PowerPC ##

```Modula-2
CONST ARCH = "ppc64";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, fr0, fr1, fr2, fr3, fr4, fr5, fr6, fr7, fr8,
  fr9, fr10, fr11, fr12, fr13, fr14, fr15, fr16, fr17, fr18, fr19, fr20, fr21, fr22, fr23, fr24, fr25, fr26,
  fr27, fr28, fr29, fr30, fr31, cr, lr, ctr, xer, fpscr, pc );
```

## RISC-V ##

```Modula-2
CONST ARCH = "riscv";
TYPE REGISTER = ( x0, x1, x2, x3, x4, x5, x6, x7, x8, x9, x10, x11, x12, x13, x14, x15, x16, x17, x18, x19,
  x20, x21, x22, x23, x24, x25, x26, x27, x28, x29, x30, x31, f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10,
  f11, f12, f13, f14, f15, f16, f17, f18, f19, f20, f21, f22, f23, f24, f25, f26, f27, f28, f29, f30, f31 );
```

## Fujitsu/Oracle/Sun SPARC ##

```Modula-2
CONST ARCH = "sparc";
TYPE REGISTER = ( g0, g1, g2, g3, g4, g5, g6, g7, g8, g9, g10, g11, g12, g13, g14, g15, g16, g17, g18, g19,
  g20, g21, g22, g23, g24, g25, g26, g27, g28, g29, g30, g31 );
```

## Zilog Z80/eZ80 ##

```Modula-2
CONST ARCH = "z80";
TYPE REGISTER = ( A, F, B, C, D, E, H, L, Atick, Ftick, Btick, Ctick, Dtick, Etick, Htick, Ltick, BC, DE, HL,
  BCtick, DEtick, HLtick, PC, SPS, SPL, I, MBASE, ADL, MADL, IEF1, IEF2, R, IXH, IXL, IXL, IYL, IX, IY );
```

Legal Notice: Any trademarks mentioned are the property of their respective owners and mentioned here only for reference.
