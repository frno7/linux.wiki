Using https://github.com/CTurt/FreeDVDBoot and https://github.com/faissaloo/wLaunchELF a bootable DVD for a PS2 slim can be created that does not require further modification to the console (e.g: FMCB or modchips).

1. Download the following 7zipped ISO image: https://femto.pw/uic3  
2. Extract and and mount the image  
3. Copy the data in the image to a directory you can write to
4. Replace `./BOOT/INITRD.GZ` with your version of `initrd.gz`  
5. Replace `./BOOT/VMLINUZ.GZ` with your version of `vmlinuz.gz`  
6. Delete `./DISC.BIN`  
7. Run `./BUILDISO.SH`  
8. Rename `../BLACKRHINO.ISO` to whatever you want  
9. Use Brasero or some other tool to burn the image you've created to a DVD-R (do not use any other type of burnable disc)  
10. Throw it into your PS2 and enjoy Linux!