The hardware zlib supports environment variables to switch between the hardware- and software implementation. Using the environment variables allows to enable/disable either hardware supported compression as well as decompression. User can analyse their application performance using any combination. It is possible to enable tracing output, helping to understand the applications behaviour and in particular the buffer sizes used for input and output buffers. Using environment variables, to control the hardware specific code, allows to keep the binary zlib interface as is.

- **ZLIB_CARD**: Card ID to be used. From version 2.0.23 the library supports intelligent selection of cards to exploit multiple cards within a system/partition. In addition this feature supports retrying failing requests on alternate cards. To use this ZLIB_CARD can be set to -1.
- **ZLIB_VERBOSE**: Turn on low level code debug-info.
- **ZLIB_TRACE**: Turn on tracing bits:
 - 0x1: General
 - 0x2: Hardware
 - 0x4: Software
 - 0x8: Generate summary
- **ZLIB_DEFLATE_IMPL**:
 - 0x00: SW, 0x01: HW The last 4 bits are used to switch between the hard- and software-implementation. The upper bits are used to control some internal optimizations. Since some of those are only useful for certain use-cases, we did not enable them by default.
 - 0x20: ZLIB_FLAG_CACHE_HANDLES Keep file-handles/worker threads to the card open/alive, even if no stream is in use anymore
 - 0x40: ZLIB_FLAG_OMIT_LAST_DICT Useful for cases like Genomics, or filesystems where the dictionary is not used after the operation completed, e.g. Z_FULL_FLUSH, etc
 - 0x80: ZLIB_FLAG_USE_POLLING Use polling mode, only for CAPI
- **ZLIB_INFLATE_IMPL**:
 - 0x00: SW, 0x01: HW Use software or hardware for inflate 
 - See above for control bits
- **ZLIB_IBUF_TOTAL**: Size of compression buffer, e. g. 768KiB. Setting this variable to 0 disables compression buffering support.
- **ZLIB_OBUF_TOTAL**: Size of decompression buffer e. g. 128KiB. Setting this variable to 0 disables decompression buffering support.
- **ZLIB_INFLATE_THRESHOLD**: Size of the threshold on the inflate output buffer on the first inflate call. If the given buffer is smaller than the threshold the library will fall back to software decompression to save overhead for trying to decompress with such small buffers. 16KiB is a good default value.
