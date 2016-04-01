To update the CAPI version of our compression FPGA card the following tools can be used:

# [capi_flash.pl](https://github.com/open-power/capiflash/blob/master/src/build/install/resources/capi_flash.pl)
# [capi-flash-script](https://github.com/mbrobbel/capi-flash-script)

The currently supported cards are manufactured by Nallatech and use Altera FPGAs. Those require *.rbf files to be used. Depending on which personalization of the card one has either the plain rbf, the compressed, or the encrypted+compressed rbf must be used.