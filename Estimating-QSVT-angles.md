# Estimation technique
The notebook for computing metaparameters is [here](https://github.com/QuCF/scripts-py/blob/estimating-QSVT-angles/tools/MI-pars-for-est-qsvt.ipynb).

The reconstruction of QSVT angles for a target condition number is performed [here](https://github.com/QuCF/scripts-py/blob/estimating-QSVT-angles/tools/MI-est-qsvt.ipynb).

# Numerical tests
Quantum circuits for various numerical tests with the estimated QSVT angles can be found in this [folder](https://github.com/QuCF/QuCF/tree/main/simulations/MI).
The notebooks for the post-processing of the numerical tests can be found [here](https://github.com/QuCF/scripts-py/blob/estimating-QSVT-angles/tools/MI-est-qsvt.ipynb).

REMARK: the git repository does not contain estimated QSVT angles for condition numbers larger than `1e5`.
One can recompute them by using [this script](https://github.com/QuCF/scripts-py/blob/estimating-QSVT-angles/tools/MI-est-qsvt.ipynb) by changing `kappa_goal_` there.