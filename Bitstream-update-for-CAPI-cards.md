To update the CAPI version of our compression FPGA card the following tools can be used:

* [capi_flash.pl](https://github.com/open-power/capiflash/blob/master/src/build/install/resources/capi_flash.pl) (recommended)
* [capi-flash-script](https://github.com/mbrobbel/capi-flash-script)

The Nallatech card can store two bitstreams. One (default:0) is loaded after power on. The other one is used to recover problems with the default bitstream (backup: 1). As consequence we recommend updating the default bitstream, reload and check if you get the expected results. If not, something has gone wrong and you can use the backup bitstream to recover the situation. Only update the backup bitstream, if you are absolutely sure that it works.

The currently supported cards are manufactured by Nallatech and use Altera FPGAs. Those require *.rbf files to be used. Depending on which personalization of the card one has either the plain rbf, the compressed, or the encrypted+compressed rbf must be used.

After the bitstream is updated a reload of the bitstream needs to be triggered:

    echo 1 > /sys/class/cxl/card0/reset

This needs to be done as superuser and please ensure that you do not run something important on the system you are using that operation. We saw older CAPI versions having problems with that. Once you tried that out a couple of times and it works, it should be stable.

If for whatever reason this soft-reload is not working, you can powercycle/reboot the system to enforce the reload of the card.

The Linux CAPI subsystem offers several sysfs interfaces. Please review the following documentation for details: [cxl driver sysfs interfaces](https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/tree/Documentation/ABI/testing/sysfs-class-cxl).

### Multiple CAPI cards in your system

If you have multiple CAPI cards in your system, it is not obvious at the first glance which one is which:

    $ lspci | grep accel
    0002:01:00.0 Processing accelerators: IBM Device 0477 (rev 01)
    0004:01:00.0 Processing accelerators: IBM Device 0477 (rev 01)

You can try using the psl_revsion sysfs entry to figure out, which card is supporting our compression feature:

    $ cat /sys/class/cxl/card0/psl_revision 
    12289
    $ cat /sys/class/cxl/card1/psl_revision 
    1

In this case card1 would be the right one.