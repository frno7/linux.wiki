_One alternative to a DVD is to boot Linux from a USB device._

Using https://github.com/CTurt/FreeDVDBoot and https://github.com/faissaloo/wLaunchELF a bootable DVD for a PlayStation 2 slim can be created that does not require further modification to the console (e.g: FMCB or modchips). This guide should work with any of the slim models listed on: https://github.com/frno7/linux/wiki/PlayStation-2-Linux-hardware-model-compatibility

1. Download the following 7zipped ISO image: https://share.dmca.gripe/dl/9Zbm8Tdz4DvLXUGB.7Z
2. Verify that the downloaded [7z](https://en.wikipedia.org/wiki/7z) archive file has [SHA256](https://en.wikipedia.org/wiki/SHA-2) `2e4d34caea43247e79b9adce9ea263a0d83951200266d82974a9cdfca8426b73`  
3. Extract and and mount the image  
4. Copy the data in the image to a directory you can write to
5. Replace `./BOOT/INITRD.GZ` (the Black Rhino initial ramdisk) with your version of `initrd.gz`  
6. Replace `./BOOT/VMLINUZ.GZ` (the 2.4 kernel) with your version of `vmlinuz.gz`  
7. Delete `./DISC.BIN` (this is used as a basis for the temporary rootfs by Black Rhino, it's not relevant to us)  
8. If your kernel needs specific parameters modify `CONFIG.TXT` accordingly  
9. Run `./BUILDISO.SH`  
10. Rename `../BLACKRHINO.ISO` to whatever you want, this is your image  
11. Use Brasero or some other tool to burn the image you've created to a DVD-R (do not use any other type of burnable disc)  
12. Throw it into your PlayStation 2 and enjoy Linux!

### Notes about launching different ELFs
The bundled KLOADER.ELF may not work for all kernels, if you'd like to launch a different ELF add it to the directory and change the `AUTOSTART_ELF` setting in `LNCHELF.CNF` to point to the ELF you'd like to execute.  

### Notes about R5900 Linux distributions and kernel versions

Linux 2.x kernels will run the Black Rhino distribution, but 4.x and 5.x kernels will not for the following reasons:

- Black Rhino has R5900 128-bit multimedia instructions (LQ, SQ, PEXTLB, PEXTLW and so on in for instance `/lib/ld.so`). MMIs are not yet supported with 4.x and 5.x, see issue [#5](https://github.com/frno7/linux/issues/5).
- Linux 2.x kernels are not [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) compatible, unlike 4.x and 5.x kernels, as explained in issue [#3](https://github.com/frno7/linux/issues/3).

The current distribution for 4.x and 5.x kernels is [[Gentoo Linux for the PlayStation 2]].