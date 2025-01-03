## Computing QSVT angles
To compute the QSVT angles (phase factors), first of all, compute Chebyschev coefficients:
```
    $qucf_pol -sel_function [function_type] -param [parameter_value] -Nd [number_of_Chebyschev_coefs]
```
This command creates an `[filename_pol].hdf5` file with Chebyschev coefficients.
Here,
- `[function_type]` is a string indicating a function approximated by a series of Chebyschev polynomials.
    Possible options are `inversion`, `gaussian`, `arcsin` etc. 
    To add new options, see the file [ApprPolynFourier.cu](https://github.com/QuCF/QuCF/blob/main/src/ApprPolynFourier.cu).
- `[parameter_value]` is a value of a parameter used by the approximated function;
- `[number_of_Chebyschev_coefs]` is the number of Chebyschev coefficients used for approximating the function `[function_type]`.

For instance:
```
    $qucf_pol -sel_function inversion -param 20 -Nd 400
```
where 
- `-sel_function inversion` means that the coefficients are computed for the inversion function,
- `-param 20`  means that the target condition number is equal to `20`,
- `-Nd 400` is the desired number of the Chebyschev coefficients.


Then, create a text file `[arbitrary_filename].ca` with the following text:
```
    filename_coefs        [filename_pol]
    output_name           [filename_angles]
    stopping_criterion    [stopping_criterion]
```
where
- `[filename_pol]` is the name of the `.hdf5` file where the Chebyschev coefficients have been saved (see above).
- `[filename_angles]` is the name of an `.hdf5` file where the QSVT angles will be saved.
- `[stopping_criterion]` is the stopping criteria (usually, `1e-12`) for the optimization procedure computing QSVT angles.

Then, launch the command
```
    $qucf_angles [arbitrary_filename] ./
```
This command computes the QSVT angles and store them to the file `[filename_angles].hdf5`.
The code for computing the QSVT angles is based on the toolkit [QSPPACK](https://github.com/qsppack/QSPPACK).

A simple example of computing the QSVT angles for the matrix inversion can be found in [this folder](https://github.com/QuCF/scripts-py/tools/QSVT-angles/inversion/test/)