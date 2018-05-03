## Requirements

### BAMTools

Clone the BAMTools repository from GitHub: https://github.com/pezmaster31/bamtools

Compile it on this way and set the environment variables for TPMCalculator:

    cd bamtools
    mkdir build
    cd build
    cmake ..
    make
    cd ..
    export BAMTOOLS_DIR=`pwd`
    export CPPFLAGS="-I $BAMTOOLS_DIR/include"
    export LDFLAGS="-L $BAMTOOLS_DIR/lib -Wl,-rpath,$BAMTOOLS_DIR/lib"

That's it. BAMTools was compiled and the env variables were set for compiling
TPMCalculator.

## Installation

After the installation of BAMTools go to the TPMCalculator folder and do make:

    make

A bin folder will be created with the TPMCalculator executable.