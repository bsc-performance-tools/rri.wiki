# Downloading, compiling and/or installing required tools

- [Clustering](https://tools.bsc.es/downloads)
- [Folding](https://github.com/bsc-performance-tools/folding)

# Downloading, compiling and installing RRI

Requires QT4 development package installed on your machine

    git submodule --recursive https://github.com/bsc-performance-tools/rri

The recursive flag enables to automatically retrieve the [lpaggreg](https://github.com/dosimont/lpaggreg) github repository, which is a dependency. Later, it will be compiled automatically thanks to CMake external project management.

    cd rri
    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/directory ..
    make
    make install