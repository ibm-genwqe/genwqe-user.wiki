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

So please take this example and create your own /etc/udev/rules.d/72-cxl.rules (or /etc/udev/rules.d/52-genwqedevices.rules) to ensure that your user has the correct access rights to the cxl device nodes in /dev.

Please note that if the access rights of your cxl device are not allowing your application to use the card, the hardware accelerated zlib will silently drop to software mode. Enable ZLIB_TRACE=0xf for debugging, if you suspect that this has happened. When trying to transparently replace zlib, there is just no interface which allows to return this error condition. So the library is trying to resolve that gracefully by dropping to software mode. But that will of course prevent the desired performance improvement or CPU load reduction.

After you have put the appropriate udev rules in place, please reload your cxl (or genwqe_card) driver:

    $ sudo rmmod cxl
    $ sudo modprobe cxl

If you encounter problems. Please file an issue, such that we can try to solve any problem.

## Check if drivers are loaded correctly

    $ lsmod
    Module                  Size  Used by
    leds_powernv            6424  0
    powernv_rng             3364  0
    ...
    cxl                   209776  0
    ipr                   146476  2

Either the cxl or the genwqe_card module should appear here, depending which version of the GZIP accelerator you are using.