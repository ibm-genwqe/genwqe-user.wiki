The hardware zlib supports environment variables to switch between the hardware- and software implementation. Using the environment variables allows to enable/disable either hardware supported compression as well as decompression. User can analyse their application performance using any combination. It is possible to enable tracing output, helping to understand the applications behaviour and in particular the buffer sizes used for input and output buffers. Using environment variables, to control the hardware specific code, allows to keep the binary zlib interface as is.

- ZLIB_CARD: Card ID to be used. From version 2.0.23 the library supports intelligent selection of cards to exploit multiple cards within a system/partition. In addition this feature supports retrying failing requests on alternate cards. To use this ZLIB_CARD can be set to -1.
- ZLIB_VERBOSE: Turn on low level code debug-info.
- ZLIB_TRACE: Turn on tracing bits:
 - 0x1: General
 - 0x2: Hardware
 - 0x4: Software (unused)
 - 0x8: Generate summary
- ZLIB_DEFLATE_IMPL: Use software or hardware for deflate: 0: SW/1: HW
- ZLIB_INFLATE_IMPL: Use software or hardware for inflate: 0: SW/1: HW
- ZLIB_IBUF_TOTAL: Size of compression buffer, e. g. 768KiB. Setting this variable to 0 disables compression buffering support.
- ZLIB_OBUF_TOTAL: Size of decompression buffer e. g. 128KiB. Setting this variable to 0 disables decompression buffering support.
- ZLIB_INFLATE_THRESHOLD: Size of the threshold on the inflate output buffer on the first inflate call. If the given buffer is smaller than the threshold the library will fall back to software decompression to save overhead for trying to decompress with such small buffers. 16KiB is a good default value.
