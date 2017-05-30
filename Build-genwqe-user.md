## Dependencies

Before you can build this code, please make sure you have installed the required packages.

- GNU make: make
- git
- help2man: Little tool to generate man-pages from help texts. Some distros have it, some don't. Please see here [help2man](https://www.gnu.org/software/help2man/)
- Compiler, libc: gcc, glibc, glibc-devel
- software version of zlib: The package name depends on the distribution you use. E.g. RHEL uses zlib and zlib-devel. If there is no development package containing zlib.h, please see instructions how to compile and install your own zlib in /opt/genwqe/include|lib.
- libcxl for ppc64le installations

## Build the code with libcxl statically included (ppc64le)

CAPI is only available for IBM System p. So all remarks in this section apply only for that platform.
The CAPI version uses libcxl to gain access to the device. libcxl should be part of most System p Linux distributions by now, such that you can just build the code linking dynamically against it. This is the recommended way.

If libcxl happens to be missing in your Linux installation (check with your package manager), you can build the genwqe-user code statically with libcxl. For this purpose you need to check out the code with libcxl included:

    $ git clone --recursive https://github.com/ibm-genwqe/genwqe-user
    Cloning into 'genwqe-user'...
    remote: Counting objects: 1949, done.
    remote: Compressing objects: 100% (78/78), done.
    remote: Total 1949 (delta 31), reused 0 (delta 0), pack-reused 1871
    Receiving objects: 100% (1949/1949), 778.54 KiB | 389.00 KiB/s, done.
    Resolving deltas: 100% (1313/1313), done.
    Checking connectivity... done.
    Submodule 'ext/libcxl' (https://github.com/ibm-capi/libcxl) registered for path 'ext/libcxl'
    Cloning into '/private/tmp/genwqe-user/ext/libcxl'...
    Submodule path 'ext/libcxl': checked out '4224b4f244acdf7846d06b37e42dd4a154630760'
    
To build libcxl the cxl.h kernel header file is required. The libcxl build will download that automatically, but if you are lacking network access you need to manually copy the file to the right location:

    $ mkdir -p genwqe-user/ext/libcxl/include/misc
    $ cp /where_ever_you_have_cxl_h/cxl.h genwqe-user/ext/libcxl/include/misc/

The most recent version can be found here: 
[cxl.h](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/include/uapi/misc/cxl.h?id=refs/tags/v4.9-rc3). Still you should try to use the one coming with the kernel you are using.

Now you can build the code:

    $ cd genwqe-user
    $ make BUNDLE_LIBCXL=1
    $ sudo make install

## Build Code not using libcxl (System z) or linking it in dynamically (System p/ppc64le)

Please clone the git and build the code as follows:

    $ git clone https://github.com/ibm-genwqe/genwqe-user
    $ cd genwqe-user
    $ make 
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

    $ sudo make install

## Setup udev rule for GenWQE card

For the case that your Linux distribution not yet have an udev rule setting the genwqe device node to read-write for everyone. You can try this:

    $ cat /etc/udev/rules.d/52-genwqedevices.rules 
    KERNEL=="genwqe*", MODE="0666"


## Setup udev rule for the CAPI card

Assuming that you like to use the CAPI card as regular user, you need to setup a udev rule for the CAPI card too:

    $ cat /etc/udev/rules.d/72-cxl.rules
    SUBSYSTEM=="cxl", ATTRS{mode}=="dedicated_process", SYMLINK="cxl/%b", MODE="0666" GROUP="root"
    SUBSYSTEM=="cxl", ATTRS{mode}=="afu_directed", \
    	KERNEL=="afu[0-9]*.[0-9]*s", SYMLINK="cxl/%b", MODE="0666" GROUP="root"
    SUBSYSTEM=="cxl", ATTRS{mode}=="afu_directed", \
    	KERNEL=="afu[0-9]*.[0-9]*m", SYMLINK="cxl/%b", MODE="0666" GROUP="root"

Please note that if the access rights of your cxl device are not allowing your application to use the card, the hardware accelerated zlib will silently drop to software mode. Enable ZLIB_TRACE=0xf for debugging, if you suspect that this has happened. When trying to transparently replace zlib, there is just no interface which allows to return this error condition. So the library is trying to resolve that gracefully by dropping to software mode. But that will of course prevent the desired performance improvement or CPU load reduction.

If you encounter problems. Please file an issue, such that we can try to solve any problem.