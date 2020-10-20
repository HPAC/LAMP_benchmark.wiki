# Welcome to the LAMP benchmark wiki!

Here I will document the versions of the languages / libraries / frameworks used, as well as their installation instructions.

## GNU GCC
Version: 8.2.0

## Intel MKL
Version: 19.0

## Pre-configuration
export LOCAL_INSTALL_DIR=${HOME}/.local

## Armadillo
Version: 9.800.x

Create `build` directory and run:
```
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$LOCAL_INSTALL_DIR" ..
```

Note: This is a template library. Compilation flags added in Makefile of experiments.

*** Eigen
Version: 3.3.7

Create `build` directory and run:
```
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$LOCAL_INSTALL_DIR" ..
```

Note: This is a template library. Compilation flags added in Makefile of experiments.


