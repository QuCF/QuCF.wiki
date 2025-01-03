## Installing
Create a folder `[QuCF]`, then:
```
    cd [QuCF] 
    git clone git@github.com:QuCF/QuCF.git
    cd QuCF/build_qucf
    source tobuild
    make
```

REMARK: you might need to correct the `-DGPU_COMPUTE_CAPABILITY` in the `tobuild` file according to your GPU device
(https://developer.nvidia.com/cuda-gpus#compute).

For post-processing QuCF simulations, one also needs [https://github.com/QuCF/scripts-py]:
```
    cd [QuCF]
    git clone git@github.com:QuCF/scripts-py.git
```
Hence, `[QuCF]/scripts-py` will contain `.py` files for post-processing simulations from `[QuCF]/QuCF`.


For computing QSVT angles (phase factors), one needs to:
```
   cd [QuCF]/QuCF/build_angles
   cmake ./
   cmake --build ./
```
and 
```
   cd [QuCF]/QuCF/build_polynomial
   cmake ./
   cmake --build ./
```
It may be necessary to adjust the `CMakeLists.txt` files in the above folders (for instance, to change `CUDA_ARCHITECTURES`,  `CMAKE_CUDA_COMPILER`, and `CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES`).

Create the following bash variables (for instance, in `~/.bashrc`):
```
   qucf_pol="[QuCF]/QuCF/build_polynomial/approx_polyn"
   qucf_angles="[QuCF]/QuCF/build_angles/compute_angles"
```
where `[QuCF]` is the root folder where QuCF and script-py codes have been cloned to.