# Welcome to the genwqe-user wiki!

## Documentation
+ [CAPI accelerated GZIP Compression Adapter User’s guide](https://www.ibm.com/developerworks/community/blogs/fe313521-2e95-46f2-817d-44a4f27eba32/entry/Introducting_the_CAPI_accelerated_GZIP_card?lang=en)
+ [Generic Work Queue Engine (GenWQE) Application Programming Guide ](https://www.ibm.com/developerworks/community/blogs/fe313521-2e95-46f2-817d-44a4f27eba32/entry/Generic_Work_Queue_Engine_GenWQE_Application_Programming_Guide?lang=en)
+ [Generic Work Queue Engine (GenWQE) introduction](https://www-01.ibm.com/support/knowledgecenter/linuxonibm/liabt/liabtkickoff.htm)
+ [IBM® SDK, Java™ Technology Edition, Version 8: Enabling hardware compression acceleration on Power Systems](https://www-01.ibm.com/support/knowledgecenter/SSYKE2_8.0.0/com.ibm.java.aix.80.doc/user/power_compression.html?lang=en)

## Packages
+ [Ubuntu GenWQE Packages](https://launchpad.net/~ibmpackages/+archive/ubuntu/genwqe)
+ [RHEL GenWQE Packages](http://www14.software.ibm.com/webapp/set2/sas/f/lopdiags/redhat/other/rhel7.html)
+ [SuSE](FIXME ... put in link)

## Feature Codes to order CAPI GenWQE FPGA cards
+ EJ1A full-height: [CAPI Compression Accelerator Adapter (FC EJ1A and EJ1B; CCIN 2CF0)](http://www-01.ibm.com/support/knowledgecenter/POWER8/p8hcd/fcej1a.htm?cp=POWER8%2F9-2-4-1-0-7)
+ EJ1B low-profile: [CAPI Compression Accelerator Adapter (FC EJ1A and EJ1B; CCIN 2CF0)](http://www-01.ibm.com/support/knowledgecenter/POWER8/p8hcd/fcej1a.htm?cp=POWER8%2F9-2-4-1-0-7)

## Feature Codes to order PCIe GenWQE FPGA cards
+ EJ12 full-height: [PCIe3 FPGA Accelerator Adapter (FC EJ12; CCIN 59AB)](http://www-01.ibm.com/support/knowledgecenter/POWER8/p8hcd/fcej12.htm?cp=POWER8%2F3-3-9-1-1-44)
+ EJ13 low-profile: [PCIe3 LP FPGA Accelerator Adapter (FC EJ13; CCIN 59AB)](http://www-01.ibm.com/support/knowledgecenter/POWER8/p8hcd/fcej13.htm?cp=POWER8%2F1-2-9-1-1-50&lang=en)

## CAPI Links

+ [General CAPI Information](http://www14.software.ibm.com/webapp/set2/sas/f/capi/home.html)
+ [What does CAPI provide?](http://www14.software.ibm.com/webapp/set2/sas/f/capi/capidetails.html)
+ [Examples for available CAPI solutions](http://www14.software.ibm.com/webapp/set2/sas/f/capi/capiexamples.html)

## Links
+ [Center for Genome Research and Biocomputing (CGRB): A better way to compress big data](https://openpowerfoundation.org/blogs/a-better-way-to-compress-big-data/?platform=hootsuite)
+ [GenWQE Linux Device Driver required for the PCIe accelerator](https://github.com/torvalds/linux/tree/master/drivers/misc/genwqe)
+ [CXL Linux Kernel Support required for the CAPI accelerator](https://github.com/torvalds/linux/tree/master/drivers/misc/cxl)
+ [Initial posting of GenWQE Linux device driver on LKML](https://lkml.org/lkml/2013/12/9/329)
+ [IBM LinuxONE™ and Open Source Demo ](https://www.youtube.com/watch?v=VWBNoIwGEjo&lnk=w3news)
+ [POWER8 Scale-Out: CAPI & Hardware Acceleration](https://www.youtube.com/watch?v=h1SE48_aHRo)
+ [POWER8 Coherent Accelerator Processor Interface (CAPI)](http://www-304.ibm.com/webapp/set2/sas/f/capi/home.html)
+ [Nallatech Collaborates with OpenPOWER Foundation](http://www.nallatech.com/capi-fpga-accelerator-platform/)
+ [POWER8 CAPI Flash: In-memory expansion to speed data access](https://www.ibm.com/developerworks/community/blogs/fe313521-2e95-46f2-817d-44a4f27eba32/entry/power8_capi_flash_in_memory_expansion_to_speed_data_access?lang=en)
+ [Convey CAPI Developer Kit for Xilinx FPGAs](http://www.conveycomputer.com/products/eaglecapidevkit/)
+ [Alpha-Data: Coherent Accelerator Processor Interface (CAPI) for POWER8](http://www.alpha-data.com/dcp/capi.php)
+ [CAPI Developers Community](https://www.ibm.com/developerworks/community/blogs/a661532e-1ec6-442f-b753-4ebb2c8f861b/entry/welcome_to_the_capi_forum?lang=en)
+ [IBM z Systems Data Compression (zEDC) for z/OS and zEDC Express](http://www-01.ibm.com/common/ssi/cgi-bin/ssialias?infotype=PM&subtype=BR&htmlfid=ZSB03059USEN)
+ [New zEDC Express Adapter Compresses Data Faster While Using Less CPU](http://ibmsystemsmag.com/mainframe/trends/IBM-Announcements/zedc_compression/)
+ [Nice animation of GenWQE card](http://berotec.ddns.net:61969/)
+ [Addressing Is The Secret Of Power8 CAPI](http://www.nextplatform.com/2015/06/22/the-secret-of-power8-capi-is-addressing/)
+ [Sam2bam: High-Performance Framework for NGS Data Preprocessing Tools](https://arxiv.org/abs/1608.01753)

## Misc

### PCIe passthru Configuration

The following information is only needed for the PCIe version of the card.

+ [Linux on IBM Systems Enabling PCI passthrough](http://www-01.ibm.com/support/knowledgecenter/linuxonibm/liabp/liabppcipassthrough.htm)

Example how to setup the hard_limit parameter in your KVM-host XML config file:

    <memory unit='KiB'>33554432</memory>
    <currentMemory unit='KiB'>33554432</currentMemory>
    <memtune>
      <hard_limit unit='KiB'>134217728</hard_limit>
    </memtune>

Not setting the hard_limit parameter correctly can result in severe performance reduction.