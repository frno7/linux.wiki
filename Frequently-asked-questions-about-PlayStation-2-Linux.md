.. contents::

What is PlayStation 2 Linux?
----------------------------

[PlayStation 2 Linux](https://github.com/frno7/linux) is a port of the [Linux kernel](https://en.wikipedia.org/wiki/Linux_kernel) to the [PlayStation 2](https://en.wikipedia.org/wiki/PlayStation_2) (officially branded as PS2) video games console developed and marketed by [Sony Computer Entertainment](https://en.wikipedia.org/wiki/Sony_Computer_Entertainment).

Does Linux work on all PlayStation 2 models?
--------------------------------------------

No, PlayStation 2 Linux is restricted to models that are compatible with [wLaunchELF](https://github.com/ps2homebrew/wLaunchELF). Review [[hardware model compatibility for PlayStation 2 Linux|PlayStation 2 Linux hardware model compatibility]] for details.

Does PlayStation 2 Linux work with unmodified hardware?
-------------------------------------------------------

Yes, models that are [[compatible with PlayStation 2 Linux|PlayStation 2 Linux hardware model compatibility]] work unmodified.

What do I need to use PlayStation 2 Linux?
------------------------------------------

You need

- a [[PlayStation 2 hardware model compatible with Linux|PlayStation 2 Linux hardware model compatibility]];
- a PlayStation 2 Memory Card with [wLaunchELF](https://github.com/ps2homebrew/wLaunchELF) installed;
- a USB memory device with PlayStation 2 Linux installed;
- additional PlayStation 2 compatible accessories, for example a TV or monitor, and a USB keyboard.

What is the R5900?
------------------

The [R5900](https://en.wikipedia.org/wiki/PlayStation_2_technical_specifications#Central_processing_unit) is the main processor of the [PlayStation 2](https://en.wikipedia.org/wiki/PlayStation_2). It runs the Linux kernel.

What is the IOP?
----------------

[[The input/output processor (IOP)]], or sub processor, is a [MIPS R3000A](https://en.wikipedia.org/wiki/R3000), or in later PlayStation 2 models a [PowerPC 405GP](https://en.wikipedia.org/wiki/PowerPC_400#PowerPC_405) emulating a MIPS R3000A. It provides a number of services, particularly for peripheral devices, such as [[USB|USB for the PlayStation 2]] devices and [[controllers|Controllers for the PlayStation 2]]. Device drivers for these are implemented as IOP modules that the Linux kernel loads as [firmware](https://en.wikipedia.org/wiki/Firmware). [IOP modules](https://github.com/frno7/iopmod) are IRX objects based on the [executable and linkable format](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) (ELF).
