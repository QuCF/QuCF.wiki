# Linear Combination of Hamiltonian Simulations (LCHS)

## Tests
LCHS simulations of linear test problems with weak (WD) and strong (SD) dissipation can be found here:
* The WD case with `kmax = 10` [with](https://github.com/QuCF/QuCF/tree/main/simulations/LCHS/WD-kmax10-AA) and [without](https://github.com/QuCF/QuCF/tree/main/simulations/LCHS/WD-kmax10-woAA) the AA of the LCHS weights
* The WD case with `kmax = 40` [with](https://github.com/QuCF/QuCF/tree/main/simulations/LCHS/WD-kmax40-AA) and [without](https://github.com/QuCF/QuCF/tree/main/simulations/LCHS/WD-kmax40-woAA) the AA of the LCHS weights
* The SD case with `kmax = 10` [with](https://github.com/QuCF/QuCF/tree/main/simulations/LCHS/SD-kmax10-AA) the AA of the LCHS weights
* The SD case with `kmax = 40` [with](https://github.com/QuCF/QuCF/tree/main/simulations/LCHS/SD-kmax40-AA) the AA of the LCHS weights


The analysis of the above cases is provided [here](https://github.com/QuCF/scripts-py/blob/main/jupyter-notebooks/NL/LCHS-test-MAIN.ipynb)

## Linear convection-diffusion equation (CDE)
The LCHS simulation done in python without invoking the LCHS circuit can be found in [this script](https://github.com/QuCF/scripts-py/blob/main/jupyter-notebooks/NL/DC-equ.ipynb).
The LCHS circuit for modeling the CDE for `t = 0.5`, `kmax = 10` is given [here](https://github.com/QuCF/QuCF/blob/main/simulations/LCHS/DiffConv/D001_t05_kmax10/dc.oracle).
The LCHS circuits for other `t` and `kmax` can be found in [this folder](https://github.com/QuCF/QuCF/tree/main/simulations/LCHS/DiffConv).




