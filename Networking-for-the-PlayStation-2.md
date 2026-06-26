Although drivers for PlayStation 2 [Ethernet](https://en.wikipedia.org/wiki/Ethernet) hardware have not been implemented yet (see issue [#19](https://github.com/frno7/linux/issues/19)), it’s easy to use a corresponding Ethernet USB adapter, for example a D-Link DUB-1312, having USB id `0b95:1790`, based on Asix Electronics AX88179 gigabit Ethernet hardware. It’s preconfigured as a loadable module with [`CONFIG_USB_NET_AX88179_178A=m`](https://github.com/frno7/linux/blob/77174dd4c8958a91aa5b76fb064a60eb68119e70/arch/mips/configs/ps2_defconfig#L1011) in `arch/mips/configs/ps2_defconfig`, installed as `kernel/drivers/net/usb/ax88179_178a.ko` in the INITRAMFS.

## Secure Shell (SSH)

The INITRAMFS is preinstalled with [Dropbear](https://en.wikipedia.org/wiki/Dropbear_(software)), for [secure shell (SSH)](https://en.wikipedia.org/wiki/Secure_Shell) services, with [`/etc/inetd.conf`](https://github.com/frno7/gentoo-mipsr5900el/blob/d84d04b2fd9d47d5cce9c1c0884026cc37d008cf/initramfs/etc/inetd.conf#L10) and programs [compiled](https://github.com/frno7/gentoo-mipsr5900el/blob/d84d04b2fd9d47d5cce9c1c0884026cc37d008cf/scripts/install-packages#L15-L17) and [installed](https://github.com/frno7/gentoo-mipsr5900el/blob/d84d04b2fd9d47d5cce9c1c0884026cc37d008cf/scripts/install-initramfs#L9-L13) in `/usr/bin`:

```
dropbear -> dropbearmulti
dropbearmulti
scp -> dropbearmulti
ssh -> dropbearmulti
```

> [!NOTE]
> You will need to install SSH keys yourself to make use of Dropbear.

> [!TIP]
> Installing your own certificates, in particular, makes it possible to login without password prompts, and automate scripted commands on PlayStation 2 hardware.