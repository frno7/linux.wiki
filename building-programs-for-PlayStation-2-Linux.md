Make sure that you have a working R5900 cross compiler, or begin by [[Building an R5900 cross compiler from sources]].

To be able to build the programs for Playstation 2 Linux, you have to decide for yourself what will be a base for the Linux. If you want to use your Linux only for launching a pare of some specific programs, then in that case after the stage where you have the cross compiler, you can try to compile your program from it's sources like this:

```
export PATH=/usr/local/ps2/bin:$PATH (that should be done only once per your terminal session; paths presented here are correct for the cross compiler built using the [[Building an R5900 cross compiler from sources]] guide.)
./configure --prefix=/usr/local/ps2/mipsr5900el-unknown-linux-gnu --host=mipsr5900el-unknown-linux-gnu
make
make PREFIX=/path/to/test/directory install
or
make install (that will installs (at least it should) everything from that source to your cross compiler directory)
```

That is correct for the dependencies only of your desired program. Dependencies of the programs, their libraries and header files, must be installed into cross compiler directory. To build the end program itself, the commands are almost the same, but you should make it using this command:
```
make CC="mipsr5900el-unknown-linux-gnu-gcc -static -static-libgcc" CXX="mipsr5900el-unknown-linux-gnu-g++ -static -static-libgcc"
```
then install it or just copy the static binary file of your program to the place where it will be launched from on your console device. You may prefer that place as the USB flash stick. In that case you may copy that file to the FAT32 partition of your USB flash stick, but for the better compatibility it is recommended to use EXT partition type such as ext2, ext3 or ext4.

To finally test it, you need to launch your kernel so eventually you can enter some commands. You already handled that part of initrd preparing, right? - if not, read the [[Building a PlayStation 2 Linux INITRAMFS root filesystem]] guide. Once you loaded to the moment where you can enter the commands, mount the partition of your USB flash stick and launch your program from there. It might be to mount the partition, to have it's file system type support, the appropriate module must be activated first. How to mount the partition... the guide about that should be searched somewhere not here...