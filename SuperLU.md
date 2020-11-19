# SuperLU Installation instructions

```
cmake 
-DCMAKE_INSTALL_PREFIX=${LOCAL_INSTALL_DIR} \
-DBUILD_SHARED_LIBS=On \
-Denable_internal_blas_lib=Off \
..
```