Make sure that you have

- installed [[wLaunchELF|https://github.com/ps2homebrew/wLaunchELF]], to be used as the [[bootloader|https://en.wikipedia.org/wiki/Bootloader]] for PlayStation 2 Linux.

Proceed by either

- downloading a precompiled ``vmlinuz`` archive from the [release assets](https://github.com/frno7/linux/releases), for either [[PAL|https://en.wikipedia.org/wiki/PAL]] or [[NTSC|https://en.wikipedia.org/wiki/NTSC]] systems, or
- [[building a PlayStation 2 Linux kernel]] to obtain a ``vmlinuz`` Linux kernel file.

The ``vmlinuz`` file should be about 4 MB, or less, depending on its configuration, and the size of the initramfs linked within the file. Now,

- copy the ``vmlinuz`` file to a [[USB drive|https://en.wikipedia.org/wiki/USB_drive]], and rename it to have an ``.elf`` [[file extension|https://en.wikipedia.org/wiki/Filename_extension]], which is required for wLaunchELF to recognise the [[ELF|https://en.wikipedia.org/wiki/Executable_and_Linkable_Format]] file format. Valid examples of names include ``vmlinuz.elf``, ``vmlinuz-5.4.123.elf``, ``linux-5.4.123.elf``, ``linux-ps2.elf``, and so on.

Finally, power on the PlayStation 2, with the USB drive inserted, and launch the kernel file using wLaunchELF to boot Linux.

> [!NOTE]
> Be aware that it can take 10 to 20 seconds, or so, before anything is displayed on the screen. Booting faster is a future improvement.