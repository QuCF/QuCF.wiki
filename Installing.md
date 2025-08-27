## Installation
Create a folder `[QuCF]`, then:
```
    cd [QuCF] 
    git clone https://github.com/QuCF/QuCF.git
    cd QuCF/build_qucf
    source tobuild
    make
```
REMARK: if necessary, correct the `-DGPU_COMPUTE_CAPABILITY` in the `tobuild` file according to your GPU device
(https://developer.nvidia.com/cuda-gpus#compute).


Create the following bash variable (for instance, in `~/.bashrc`):
```
    qucf="[QuCF]/QuCF/build_qucf/QuCF"
```
To launch QuCF, use (in an arbitrary working directory)
```
    $qucf [circuit_file] [path_to_circuit_file]
```
where `[circuit_file]` is the name of an `.oracle` file describing a quantum circuit to emulate, and 
`[path_to_circuit_file]` is the path to the file `[circuit_file].oracle`. 


For post-processing QuCF simulations, one can use [these notebooks](https://github.com/QuCF/scripts-py):
```
    cd [QuCF]
    git clone git@github.com:QuCF/scripts-py.git
```
Hence, `[QuCF]/scripts-py` will contain notebooks for post-processing simulations from `[QuCF]/QuCF`.


For computing QSVT angles (phase factors), build the following packages:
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
If necessary, adjust the `CMakeLists.txt` files in the above folders (for instance, change `CUDA_ARCHITECTURES`).
<!-- If necessary, adjust the `CMakeLists.txt` files in the above folders (for instance, change `CUDA_ARCHITECTURES`,  `CMAKE_CUDA_COMPILER`, or `CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES`). -->



[OPTIONAL]: create the following bash variables (for instance, in `~/.bashrc`):
```
   qucf_pol="[QuCF]/QuCF/build_polynomial/approx_polyn"
   qucf_angles="[QuCF]/QuCF/build_angles/compute_angles"
```