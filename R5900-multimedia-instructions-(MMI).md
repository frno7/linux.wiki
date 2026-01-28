The R5900 has a set of multimedia instructions (MMI) operating on the 128-bit general purpose registers (GPR). Each register is partitioned into parallel integer fields of 16×8 bits, 8×16 bits, 4×32 bits, or 2×64 bits, or floating-point fields of 4×32 bits, depending on the instruction.

The R5900 MMIs are very similar to the [MIPS SIMD architecture](https://en.wikipedia.org/wiki/MIPS_architecture#MIPS_SIMD_architecture_(MSA)) (MSA). Both have 32, 128-bit wide vector registers, for instance. Notable differences:

- R5900 MMI registers alias general purpose registers (GPRs), as opposed to aliasing floating-point registers as is the case for MSA (if its implementation has a 64-bit FPU).
- FIXME: IEEE 754 compliancy, etc.

The base o32 and n32 MIPS ABIs are extended to allow use of R5900 MMIs. The ABI extension is compatible with the base ABIs in the sense that existing machine code link and run unchanged on systems supporting R5900 MMIs, meaning there are no incompatibilities between the base o32 and n32, and the extended R5900 MMI ABI. In particular, the extension doesn’t change the base ABI data types layout, alignment, nor [calling convention](https://en.wikipedia.org/wiki/Calling_convention) (callee-saved, call-clobbered (temporary) or callee-saved status of the
aliased GPRs). However, vector data types are considered part of the extended R5900 MMI ABI.
