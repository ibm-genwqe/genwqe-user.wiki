To get an idea how the hardware accelerator performs on your system you can of course use the accelerated version of gzip/gunzip. But if you like to see what you get in a multithreaded environment, you can use zlib_mt_perf and the associated zlib_mt_perf.sh script.

You can toggle between hardware and software operation mode. And you can see the influence of running multiple threads on the accumulated throughput of the solution.

Here an example using software compression/decompression:

    ~/genwqe-user$ /opt/genwqe/bin/genwqe/zlib_mt_perf.sh -ASW

And here is how to start the measurement for the GenWQE accelerator:

    ~/genwqe-user$ /opt/genwqe/bin/genwqe/zlib_mt_perf.sh -AGENWQE
