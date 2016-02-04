## Dependencies

Before you can build this code, please make sure you have installed the required packages.

- GNU make: make
- git
- help2man: Little tool to generate man-pages from help texts. Some distros have it, some don't. Please see here [help2man](https://www.gnu.org/software/help2man/)
- Compiler, libc: gcc, glibc, glibc-devel
- software version of zlib: The package name depends on the distribution you use. E.g. RHEL uses zlib and zlib-devel. If there is no development package containing zlib.h, please see instructions how to compile and install your own zlib in /opt/genwqe/include|lib.

## Build this Code

If your distribution uses a recently old software zlib and has the development package installed, you do not need to install a private zlib. Else you want to follow the following steps to build your own software zlib.

    wget http://www.zlib.net/zlib-1.2.8.tar.gz
    tar xfvz zlib-1.2.8.tar.gz
    cd zlib-1.2.8
    CFLAGS=-O2 ./configure --prefix=/opt/genwqe
    make
    sudo make install

For our System p version including CAPI support you need libcxl which can be found here: https://github.com/ibm-capi/libcxl. genwqe-user and libcxl must be in the same directory. The libcxl build requires an internet connection to download the cxl.h kernel header file. If you do not have that, you need to copy the file manually into the build tree.

    git clone https://github.com/ibm-capi/libcxl
    cd libcxl
    make

In a new version of the code we included libcxl as a git submodule. You may need to do the following steps to sync it up, in case you build for your System p:

    cd genwqe-user
    git submodule init
    Submodul 'ext/libcxl' (https://github.com/ibm-capi/libcxl) für Pfad 'ext/libcxl' in die Konfiguration eingetragen.
    git submodule update
    Klone nach 'ext/libcxl' ...
    remote: Counting objects: 274, done.
    remote: Total 274 (delta 0), reused 0 (delta 0), pack-reused 274
    Empfange Objekte: 100% (274/274), 82.20 KiB | 0 bytes/s, Fertig.
    Löse Unterschiede auf: 100% (178/178), Fertig.
    Prüfe Konnektivität ... Fertig.
    Submodul-Pfad: 'ext/libcxl': '4224b4f244acdf7846d06b37e42dd4a154630760' ausgecheckt

Building this software should work out of the box if you have installed all required packages. Here an example how it should look like:

    git clone https://github.com/ibm-genwqe/genwqe-user
    cd genwqe-user
    make 
    make[1]: Entering directory '/home/haver/genwqe-user/lib'
	[CC]	wrapper.o
	[CC]	wrapper.o
	[CC]	hardware.o
	[CC]	hardware.o
	[CC]	software.o
	[CC]	software.o
	[CC]	libzHW.o
	[CC]	libzHW.o
	[CC]	inflate.o
	[CC]	inflate.o
	[CC]	deflate.o
	[CC]	deflate.o
	[LD]	__libzHW.o
	[CC]	libddcb.o
	[CC]	libddcb.o
	[CC]	ddcb_card.o
	[CC]	ddcb_card.o
	[LD]	__libDDCB.o
	[CC]	libcard.o
	[CC]	libcard.o
	[LD]	__libcard.o
	[LD]	__libzADC.o
	[CC]	libzADC-4.0.2-12-g9ca4-dirty.so
	[CC]	libzHW-4.0.2-12-g9ca4-dirty.so
	[CC]	libcard-4.0.2-12-g9ca4-dirty.so
	[CC]	libDDCB-4.0.2-12-g9ca4-dirty.so
    make[1]: Leaving directory '/home/haver/genwqe-user/lib'
    make[1]: Entering directory '/home/haver/genwqe-user/tools'
	[CC]	force_cpu.o
	[CC]	force_cpu.o
	[CC]	genwqe_vpd_common.o
	[CC]	genwqe_vpd_common.o
	[CC]	genwqe_update.o
	[CC]	genwqe_update.o
	[CC]	genwqe_gzip.o
	[CC]	genwqe_gzip.o
	[CC]	genwqe_gunzip.o
	[CC]	zlib_mt_perf.o
	[CC]	zlib_mt_perf.o
	[CC]	genwqe_memcopy.o
	[CC]	genwqe_memcopy.o
	[CC]	genwqe_echo.o
	[CC]	genwqe_echo.o
	[CC]	genwqe_peek.o
	[CC]	genwqe_peek.o
	[CC]	genwqe_poke.o
	[CC]	genwqe_poke.o
	[CC]	genwqe_cksum.o
	[CC]	genwqe_cksum.o
	[CC]	genwqe_vpdconv.o
	[CC]	genwqe_vpdconv.o
	[CC]	genwqe_vpdupdate.o
	[CC]	genwqe_vpdupdate.o
	[CC]	csv2bin.o
	[CC]	csv2bin.o
	[CC]	genwqe_update
	[CC]	genwqe_gzip
	[CC]	genwqe_gunzip
	[CC]	zlib_mt_perf
	[CC]	genwqe_memcopy
	[CC]	genwqe_echo
	[CC]	genwqe_peek
	[CC]	genwqe_poke
	[CC]	genwqe_cksum
	[CC]	genwqe_vpdconv
	[CC]	genwqe_vpdupdate
	[CC]	csv2bin
    make[1]: Leaving directory '/home/haver/genwqe-user/tools'

    sudo make install

## Setup udev rule for GenWQE card

For the case that your Linux distribution not yet have an udev rule setting the genwqe device node to read-write for everyone. You can try this:

    cat /etc/udev/rules.d/52-genwqedevices.rules 
    KERNEL=="genwqe*", MODE="0666"


## Setup udev rule for the CAPI card

Assuming that you like to use the CAPI card as regular user, you need to setup a udev rule for the CAPI card too:

    cat /etc/udev/rules.d/72-cxl.rules
    SUBSYSTEM=="cxl", ATTRS{mode}=="dedicated_process", SYMLINK="cxl/%b", MODE="0666" GROUP="root"
    SUBSYSTEM=="cxl", ATTRS{mode}=="afu_directed", \
    	KERNEL=="afu[0-9]*.[0-9]*s", SYMLINK="cxl/%b", MODE="0666" GROUP="root"
    SUBSYSTEM=="cxl", ATTRS{mode}=="afu_directed", \
    	KERNEL=="afu[0-9]*.[0-9]*m", MODE="0666" GROUP="root"


If you encounter problems. Please file an issue, such that we can try to solve any problem.
