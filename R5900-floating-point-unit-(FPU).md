The R5900 [[floating-point unit (FPU)|https://en.wikipedia.org/wiki/Floating-point_unit]] is not compliant with the [[IEEE 754|https://en.wikipedia.org/wiki/IEEE_754]] standard, as required by the [[R5900 processor specific ABI (psABI)]]. The FPU is therefore emulated in software by the R5900 Linux kernel. This emulation is accurate but slow. The R5900 FPU hardware has the following limitations:

- [[not a number (NaN)|https://en.wikipedia.org/wiki/NaN]] and plus/minus infinities are not supported;
- exception mechanisms are not fully supported;
- denormalized numbers are not supported;
- rounding towards nearest and plus/minus infinities are not supported;
- computed results usually differs in the least significant bit;
- saturating instructions can differ more than the least significant bit.

Since only rounding towards zero is supported, the two least significant bits of FCR31 are hardwired to ``01``.

Finally, the R5900 FPU has some anomalies in the instruction set; not all opcode encodings are standard and some opcodes are extra. The output of the command ``grep 'FP_.*EE' binutils/opcodes/mips-opc.c`` with ``EE`` in the ``membership`` field are extra, and those with ``EE`` in the ``exclusions`` field are missing. See [[[PATCH] Support for MIPS R5900 (Sony Playstation 2)|https://sourceware.org/ml/binutils/2012-11/msg00360.html]].

> [!TIP]
> Forthcoming [[R5900 multimedia instructions (MMI)]] support is expected to increase numerical performance significantly. Review issues [#3](../../issues/3) and [#5](../../issues/5) for more details.