This program takes in two kinds of formats

* LArLite files
* RawDigitWriter ntuples

### RawDigitWritier ntuples

You can make these for any raw or swizzled file using the RawDigitWriter_module found in uboonecode/uboone/RawData/util.


First step is to setup a [uboone code environment](https://github.com/twongjirad/LArLiteSoftCookBook/wiki/Setup-UbooneCode-Enviroment).  The last successful build used uboonecode version v05_08_00 (e9:prof).

This version should setup the uboonedaq_dataproducts needed to swizzle.

Once everything is built, you can run the module by running:

     lar -c uboone_rawdigit_writer.fcl -s [swizzled file]

or

    lar -c uboone_rawdigit_writer_fromraw.fcl -s [ubdaq binary file]

The output of a successful job is rawdigits.root


Note:  not sure what the rules are for pushing into develop.  So you can find the fcl files above here:

    /uboone/app/users/tmw/dev/v05_08_00_swizzler/srcs/uboonecode/uboone/RawData/utils/uboone_rawdigit_writer.fcl
    /uboone/app/users/tmw/dev/v05_08_00_swizzler/srcs/uboonecode/uboone/RawData/utils/uboone_rawdigit_writer_fromraw.fcl


