# Computation of the QSP angles (phase factors) for Hamiltonian simulations

We use the code developed [here](http://dx.doi.org/10.22331/q-2019-10-07-190).
The original code can be found [here](https://github.com/microsoft/Quantum-NC/tree/main/src/simulation/qsp).

We use a slightly modified version of this code which can be found [here](https://github.com/QuCF/scripts-py/tree/main/compute-QSP-angles).
The code must be compiled first:
```
git clone git@github.com:QuCF/scripts-py.git
cd scripts-py/compute-QSP-angles/test-qsp/
dotnet build
```

After the compilation, one can use [this script](https://github.com/QuCF/scripts-py/blob/main/tools/compute-QSP-angles.ipynb) for the computation of the QSP angles for Hamiltonian simulations.