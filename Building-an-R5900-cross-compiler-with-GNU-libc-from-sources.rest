*The [[R5900|https://en.wikipedia.org/wiki/PlayStation_2_technical_specifications#Central_processing_unit]] is the main processor of the [[PlayStation 2|https://en.wikipedia.org/wiki/PlayStation_2]] and this is a general guide to building an R5900 cross compiler from sources. There is also a specific guide to [[building an R5900 cross compiler with Musl from sources]].*

An R5900 cross compiler can used to compile a [[Linux kernel|Building-a-PlayStation-2-Linux-kernel]], [[IOP modules|Building-PlayStation-2-IOP-modules]], programs and libraries for the PlayStation 2.

.. contents::

Prerequisites
=============

- You will need the following libraries installed on your build system: gmp, mpfr, mpc and openssl.
- Choose a directory where you put your sources.
- Choose another directory where you install your builds. In this guide, it is ``/usr/local/ps2``. To reflect this, update the ``PATH`` environment variable for your shell with ``PATH=/usr/local/ps2/bin:"$PATH"`` followed by ``export PATH``.


Install the R5900 Linux 5.4 kernel headers
==========================================

In your chosen source directory, clone the PlayStation 2 kernel sources with ::

 git clone https://github.com/frno7/linux.git

then ``cd linux`` and check out version 5.4 with ``git checkout -b ps2-v5.4 origin/ps2-v5.4``. Create the cross compiler installation directory with ::

 mkdir -p /usr/local/ps2/mipsr5900el-unknown-linux-gnu

Now do ::

 make ARCH=mips headers_install INSTALL_HDR_PATH=/usr/local/ps2/mipsr5900el-unknown-linux-gnu

Build and install R5900 Gnu Binutils 2.34
=========================================

Download the source for Gnu Binutils version 2.34 and do ``mkdir build && cd build`` in its source directory. Now do ::

 ../configure --prefix=/usr/local/ps2 --target=mipsr5900el-unknown-linux-gnu --enable-shared --enable-plugins --disable-werror

followed by ``make && make install``.

Build and install an R5900 GCC stage 1 compiler
===============================================

Download the source for GCC 9.2 and go to its directory. Edit the file ``libsanitizer/asan/asan_linux.cc`` and add the line ``#include <linux/limits.h>``. This is needed for compatibility with glibc. Do ``mkdir build && cd build`` and then ::

 ../configure --prefix=/usr/local/ps2 --target=mipsr5900el-unknown-linux-gnu --enable-languages=c --includedir=/usr/local/ps2/mipsr5900el-unknown-linux-gnu/include --disable-nls --disable-shared --disable-libssp --disable-libmudflap --disable-threads --disable-libgomp --disable-libquadmath --disable-target-libiberty --disable-target-zlib --without-ppl --without-cloog --with-headers=no --disable-libatomic --with-llsc=no --with-float=soft --disable-multilib

followed by ``make && make install``.

Note that, at this time, the FPU is emulated in software. See issue `#3 <https://github.com/frno7/linux/issues/3>`_ for details.

Build and install a provisional Gnu glibc 2.13
==============================================

Download the source for Gnu glibc 2.13 and go to its directory. To build the newest glibc, version 2.13 is needed to obtain a provisional R5900 compiler with libatomic and libstdc++.

Apply the patches ``glibc-2.13-cross_hacks-3.patch`` and ``glibc-2.13_locale_t_compat.patch`` from https://github.com/Arch91/PS2Linux_v5.X_assistance/tree/main/patches

Do ``cd /usr/local/ps2/lib/gcc/mipsr5900el-unknown-linux-gnu/9.2.0`` followed by ``ln -s libgcc.a libgcc_eh.a`` and then ``cd -`` to go back to the glibc 2.13 source directory. Now do ``mkdir build && cd build`` and then ``echo "libc_cv_forced_unwind=yes" > config.cache`` followed by ``echo "libc_cv_c_cleanup=yes" >> config.cache`` and finally ::

 ../configure mipsel-linux --prefix=/usr/local/ps2/mipsr5900el-unknown-linux-gnu --host=mipsr5900el-unknown-linux-gnu --enable-shared --with-headers=/usr/local/ps2/mipsr5900el-unknown-linux-gnu/include --enable-add-ons --with-tls --with-__thread --without-fp --cache-file=config.cache

followed by ``make && make install``.

Build and install an R5900 GCC stage 2 compiler
===============================================

Go back to the GCC 9.2 ``build`` directory and do ``make distclean`` followed by ``cd .. && rm -rf build && mkdir build && cd build``. Do ::

 ../configure --prefix=/usr/local/ps2 --target=mipsr5900el-unknown-linux-gnu --enable-languages=c,c++ --includedir=/usr/local/ps2/mipsr5900el-unknown-linux-gnu/include --enable-libatomic --with-llsc=yes --with-float=soft --disable-multilib

followed by ``make && make install``.

Build and install Gnu glibc 2.30
================================

Download the source for Gnu glibc version 2.30 and do ``mkdir build && cd build`` in its source directory. Do ``echo "libc_cv_forced_unwind=yes" > config.cache`` followed by ``echo "libc_cv_c_cleanup=yes" >> config.cache`` and then ::

 ../configure mipsel-linux --prefix=/usr/local/ps2/mipsr5900el-unknown-linux-gnu --build=i686-pc-linux-gnu --host=mipsr5900el-unknown-linux-gnu --enable-shared --with-headers=/usr/local/ps2/mipsr5900el-unknown-linux-gnu/include --enable-add-ons --with-tls --with-__thread --without-fp --disable-experimental-malloc --with-pkgversion="GNU libc v2.30, nothing special" --cache-file=config.cache

followed by ``make``. Now, instead of overwriting the glibc version 2.13, do ::

 GLIBC_DIR=$(pwd) && make DESTDIR=$GLIBC_DIR/glibc_installed install
 rm -rf /usr/local/ps2/mipsr5900el-unknown-linux-gnu/bin/{catchsegv,gencat,getconf,getent,iconv,ldd,locale,localedef,mtrace,pcprofiledump,rpcgen,sprof,tzselect,xtrace}

and then ::

 rm -rf /usr/local/ps2/mipsr5900el-unknown-linux-gnu/libexec
 rm -rf /usr/local/ps2/mipsr5900el-unknown-linux-gnu/sbin
 rm -rf /usr/local/ps2/mipsr5900el-unknown-linux-gnu/include/{aio.h,aliases.h,alloca.h,a.out.h,argp.h,argz.h,ar.h,arpa,assert.h,bits,byteswap.h,complex.h,cpio.h,crypt.h,ctype.h,dirent.h,dlfcn.h,elf.h,endian.h,envz.h,err.h,errno.h,error.h,execinfo.h,fcntl.h,features.h,fenv.h,fmtmsg.h,fnmatch.h,fpregdef.h,fpu_control.h,fstab.h,fts.h,ftw.h,_G_config.h,gconv.h,getopt.h,glob.h,gnu,gnu-versions.h,grp.h,gshadow.h,iconv.h,ieee754.h,ifaddrs.h,inttypes.h,langinfo.h,lastlog.h,libgen.h,libintl.h,libio.h,limits.h,link.h,locale.h,malloc.h,math.h,mcheck.h,memory.h,mntent.h,monetary.h,mqueue.h,net,netash,netatalk,netax25,netdb.h,neteconet,netinet,netipx,netiucv,netpacket,netrom,netrose,nfs,nl_types.h,nss.h,obstack.h,paths.h,poll.h,printf.h,protocols,pthread.h,pty.h,pwd.h,re_comp.h,regdef.h,regex.h,regexp.h,resolv.h,rpc,rpcsvc,sched.h,scsi/scsi.h,scsi/scsi_ioctl.h,scsi/sg.h,search.h,semaphore.h,setjmp.h,sgidefs.h,sgtty.h,shadow.h,signal.h,spawn.h,stab.h,stdint.h,stdio_ext.h,stdio.h,stdlib.h,string.h,strings.h,stropts.h,sys,syscall.h,sysexits.h,syslog.h,tar.h,termio.h,termios.h,tgmath.h,thread_db.h,time.h,ttyent.h,ucontext.h,ulimit.h,unistd.h,ustat.h,utime.h,utmp.h,utmpx.h,values.h,wait.h,wchar.h,wctype.h,wordexp.h,xlocale.h}
 rm -rf /usr/local/ps2/mipsr5900el-unknown-linux-gnu/lib/{crt*,gconv,gcrt1.o,ld-2.13.so,ld.so.1,libanl*,libBrokenLocale*,libbsd-compat.a,libc-2.13.so,libc.*,libcidn*,libc_nonshared.a,libcrypt*,libdl*,libg.a,libieee.a,libm-2.13.so,libm.*,libmcheck.a,libmemusage.so,libnsl*,libnss*,libpcprofile.so,libpthread*,libresolv*,librpcsvc.a,librt*,libSegFault.so,libthread_db*,libutil*,Mcrt1.o,Scrt1.o}

Finally, install glibc version 2.30 with ::

 cp -rdf glibc_installed/usr/local/ps2/mipsr5900el-unknown-linux-gnu/* /usr/local/ps2/mipsr5900el-unknown-linux-gnu/

Build and install the final R5900 GCC stage 3 compiler
======================================================

Begin by removing the stage 2 compiler with ::

 rm -rf /usr/local/ps2/bin/mipsr5900el-unknown-linux-gnu-{c++,cpp,g++,gcc,gcc-9.2.0,gcc-ar,gcc-nm,gcc-ranlib,gcov,gcov-dump,gcov-tool}
 rm -rf /usr/local/ps2/lib/{gcc,libcc1*}
 rm -rf /usr/local/ps2/libexec/gcc
 rm -rf /usr/local/ps2/share/gcc-9.2.0
 rm -rf /usr/local/ps2/mipsr5900el-unknown-linux-gnu/include/c++
 rm -rf /usr/local/ps2/mipsr5900el-unknown-linux-gnu/lib/{libasan*,libatomic*,libgcc_s.*,libgomp*,libsanitizer.spec,libssp*,libstdc*,libsupc*,libubsan*}

Go back to the GCC 9.2 ``build`` directory and do ``make distclean`` followed by ``cd .. && rm -rf build && mkdir build && cd build``. Do ::

 ../configure --prefix=/usr/local/ps2 --target=mipsr5900el-unknown-linux-gnu --enable-languages=c,c++ --includedir=/usr/local/ps2/mipsr5900el-unknown-linux-gnu/include --enable-libatomic --with-llsc=yes --with-float=soft --disable-multilib

followed by ``make && make install`` and finally

```
cd gcc-9.2.0
cat gcc/limitx.h gcc/glimits.h gcc/limity.h > /usr/local/ps2/lib/gcc/mipsr5900el-unknown-linux-gnu/9.2.0/include-fixed/limits.h
cd /usr/local/ps2/lib/gcc/mipsr5900el-unknown-linux-gnu/9.2.0/include-fixed/
sed -i '1s/1992/1991/; 36,57d' limits.h
```

Now your R5900 cross compiler called ``mipsr5900el-unknown-linux-gnu`` is ready!