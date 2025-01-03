# Computation of the QSP angles (phase factors) for Hamiltonian simulations

The [Haah method](http://dx.doi.org/10.22331/q-2019-10-07-190) is used for computing angles (phase factors) for the QSP circuit based on the formulation of [Low&Chung_2019](https://quantum-journal.org/papers/q-2019-07-12-163/) for performing fully-coherent Hamiltonian simulations.
The original code can be found in [Microsoft Quantum-NC](https://github.com/microsoft/Quantum-NC/tree/main/src/simulation/qsp).

A slightly modified version of the Haah method can be found [in this folder](https://github.com/QuCF/scripts-py/tools/tree/main/compute-QSP-angles).
The code must be compiled first:
```
cd [QuCF]/scripts-py/tools/compute-QSP-angles/test-qsp/
dotnet build
```

After the compilation, one can use [this notebook](https://github.com/QuCF/scripts-py/blob/main/tools/compute-QSP-angles.ipynb) for the computation of the QSP angles for Hamiltonian simulations.