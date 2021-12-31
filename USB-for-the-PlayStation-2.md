The PlayStation 2 Linux kernel has a ``ohci-ps2.ko`` device driver for the two [[USB 1.1|https://en.wikipedia.org/wiki/USB_1.1]] ports with an [[open host controller interface|https://en.wikipedia.org/wiki/Open_Host_Controller_Interface]] (OHCI) compatible controller.

The current OHCI device driver has a 256 KiB buffer limit. This may cause problems with for example wifi USB devices that may require more memory.

Issues
------

See
[[#2|https://github.com/frno7/linux/issues/2]] and
[[#17|https://github.com/frno7/linux/issues/17]].