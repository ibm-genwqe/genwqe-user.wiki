## Welcome to the genwqe-user wiki!

### Documentation
+ [Generic Work Queue Engine (GenWQE) introduction](https://www-01.ibm.com/support/knowledgecenter/linuxonibm/liabt/liabtkickoff.htm)
+ [Generic Work Queue Engine (GenWQE) Application Programming Guide ](https://www.ibm.com/developerworks/community/blogs/fe313521-2e95-46f2-817d-44a4f27eba32/entry/Generic_Work_Queue_Engine_GenWQE_Application_Programming_Guide?lang=en)
+ [IBM® SDK, Java™ Technology Edition, Version 8: Enabling hardware compression acceleration on Power Systems](https://www-01.ibm.com/support/knowledgecenter/SSYKE2_8.0.0/com.ibm.java.aix.80.doc/user/power_compression.html?lang=en)

### IBM System p
#### Feature Codes to order GenWQE FPGA cards
+ EJ12 regular height: [PCIe3 FPGA Accelerator Adapter (FC EJ12; CCIN 59AB)](http://www-01.ibm.com/support/knowledgecenter/POWER8/p8hcd/fcej12.htm?cp=POWER8%2F3-3-9-1-1-44)
+ EJ13 low profile: [PCIe3 LP FPGA Accelerator Adapter (FC EJ13; CCIN 59AB)](http://www-01.ibm.com/support/knowledgecenter/POWER8/p8hcd/fcej13.htm?cp=POWER8%2F1-2-9-1-1-50&lang=en)

#### PCIe passthru Configuration
+ [Linux on IBM Systems Enabling PCI passthrough](http://www-01.ibm.com/support/knowledgecenter/linuxonibm/liabp/liabppcipassthrough.htm)

Example how to setup the hard_limit parameter in your KVM-host XML config file:

    <memory unit='KiB'>33554432</memory>
    <currentMemory unit='KiB'>33554432</currentMemory>
    <memtune>
      <hard_limit unit='KiB'>134217728</hard_limit>
    </memtune>

Not setting the hard_limit parameter correctly can result in severe performance reduction.

## Dependencies

Before you can build this code, please make sure you have installed the required packages.

- GNU make: make
- git
- Compiler, libc: gcc, glibc, glibc-devel
- software version of zlib: The package name depends on the distribution you use. E.g. RHEL uses zlib and zlib-devel

## Build this Code

Building this software should work out of the box if you have installed all required packages. Here an example how it should look like:

    [haver@fpga04g1 genwqe-user]$ make 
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
    [haver@fpga04g1 genwqe-user]$ 

If you encounter problems. Please file an issue, such that we can try to solve any problem.

## Build and install private version of software zlib

Our hardware accelerated libz loads the software libz automatically using the dlopen/dlsym mechanism. If it happens that you have a very old Linux distro using a very old libz e.g. RHEL6.x using libz-1.2.3, the software fall-back mechanism does not work. Our lib requires at least 1.2.8. To overcome this problem, you can install a recent libz version in /opt/genwqe/lib, where our library searches first once it tries to load the software libz. The next sections describe how you install your private version of libz on your old distribution.

1) Go to http://www.zlib.net/ and download at least zlib-1.2.8.tar.gz.

2) Unpack the sources

    tar xfvz zlib-1.2.8.tar.gz

3) Build them with

    cd zlib-1.2.8
    CFLAGS=-O3 ./configure --prefix=/opt/genwqe
    make

Normally you might assume that the ./configure step selects something like optimization (-O3) automatically. This seems not to be the case for libz. Therefore setting CFLAGS to something useful, is really what you like to do here. Otherwise you get a software zlib without optimization, and that might be slow depending on the platform you run the code onto.

4) Install the resulting library with

    sudo make install

5) Rebuild our software such that it will compile against the recent libz version. /opt/genwqe is used for searching headers and the software libz prior using the distribution version.

    make clean all

If you miss to rebuild the code, you might get header/library version mismatch. Use ZLIB_TRACE=0xf to see if something does not work as expected.

### Links
+ [Initial posting of GenWQE Linux device driver on LKML](https://lkml.org/lkml/2013/12/9/329)
+ [IBM LinuxONE™ and Open Source Demo ](https://www.youtube.com/watch?v=VWBNoIwGEjo&lnk=w3news)
+ [ POWER8 Scale-Out: CAPI & Hardware Acceleration](https://www.youtube.com/watch?v=h1SE48_aHRo)
+ [POWER8 Coherent Accelerator Processor Interface (CAPI)](http://www-304.ibm.com/webapp/set2/sas/f/capi/home.html)
+ [Nallatech Collaborates with OpenPOWER Foundation](http://www.nallatech.com/capi-fpga-accelerator-platform/)
+ [POWER8 CAPI Flash: In-memory expansion to speed data access](https://www.ibm.com/developerworks/community/blogs/fe313521-2e95-46f2-817d-44a4f27eba32/entry/power8_capi_flash_in_memory_expansion_to_speed_data_access?lang=en)
+ [Convey CAPI Developer Kit for Xilinx FPGAs](http://www.conveycomputer.com/products/eaglecapidevkit/)
+ [Alpha-Data: Coherent Accelerator Processor Interface (CAPI) for POWER8](http://www.alpha-data.com/dcp/capi.php)
+ [CAPI Developers Community](https://www.ibm.com/developerworks/community/blogs/a661532e-1ec6-442f-b753-4ebb2c8f861b/entry/welcome_to_the_capi_forum?lang=en)
+ [IBM z Systems Data Compression (zEDC) for z/OS and zEDC Express](http://www-01.ibm.com/common/ssi/cgi-bin/ssialias?infotype=PM&subtype=BR&htmlfid=ZSB03059USEN)
+ [New zEDC Express Adapter Compresses Data Faster While Using Less CPU](http://ibmsystemsmag.com/mainframe/trends/IBM-Announcements/zedc_compression/)

