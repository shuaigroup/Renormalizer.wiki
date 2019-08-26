It's a pity but currently we have little specific documentations in the codes. 
This is a gentle guide on the basic structure of the code which might be helpful if you find diving into the source overwhelming.


# Python Prerequisite

Renormalizer uses some advanced feature of Python. If you're not familiar with it, we recommend you the following resources:
- Type annotation. [PEP484](https://www.python.org/dev/peps/pep-0484/) and [a simple introduction in Chinese](https://zhuanlan.zhihu.com/p/37239021).
- Decorators. [Primer on python decorators](https://realpython.com/primer-on-python-decorators/).
- Magic methods. [Official document](https://docs.python.org/3/reference/datamodel.html) and an [easy-to-read introduction](https://rszalski.github.io/magicmethods/).

The project also uses other fancy features such as f-string, which are relatively easy to understand by simple googling.

# Structure of the directory
There are several directories in the root directory of the Renormalizer package:
- `lib`. Third-party functions. Some are modified to best suit our use-case.
- `model`. Provides `Phonon`, `Mol` and `MolList` which describe the physical model we're trying to calculate.
- `mps`. The core functionalities. Provides `Mps`, `Mpo` and so on.
- `sbm`. Codes to solve the spin-boson model.
- `spectra`. Codes to calculate spectra.
- `tests`. Some helper for tests.
- `transport`. Codes to simulate charge transport and calculate mobility.
- `utils`. Miscellaneous utilities. Configurations for the calculations and the `TdMpsJob` base class.

# The `Matrix` class

The `Matrix` class defined in `Renormalizer.mps.matrix` is one of the fundamental class in Renormalizer. You can think of it as a wrapper for NumPy array. 

Why is this necessary? There are a couple of reasons and the most important one is that
we want to use not only NumPy CPU array but also CuPy GPU array. 
The device of the array we wish to use (including the float point precision) is defined in `Renoarmalizer.mps.backend`.
Once they are set, every matrix created by `Matrix` will be in that device and float point precision.

# The `Mps` class, and others
The central concept of matrix product states, MPS and MPO, are defined as class, 
in `Renormalizer.mps.mps` and `Renormalizer.mps.mpo` respectively.
The common features of MPS and MPO such as dumping/loading are extracted as another class called `MatrixProduct`, which is the
base class for `Mps` and `Mpo`. 

For finite temperature calculation, matrix product density matrix (`MpDm`) is defined, which has features
from both `Mps` and `Mpo`. 
There are two kinds of `MpDm`. 
The first is based on the thermal field dynamics and the second treats density matrix as an MPO (`MpdmFull`).

A diagram for the relationship is shown below:

![Mps](https://user-images.githubusercontent.com/22628546/63631468-89a29280-c65a-11e9-923f-dd89f9324a4d.png)

# The `TdMpsJob` class
The `TdMpsJob` class defined in `Renormalizer.utils.tdmps` serves as an infrastructure for all TD-DMRG calculations.
Primarily it handles logging and output. A diagram for classes related to TdMps calculation is shown below (open in new tab for a clearer view):

![TdMpsJob](https://user-images.githubusercontent.com/22628546/63632136-88299800-c663-11e9-9651-c653ee24dd00.png)

The `TdMpsJob` class lies in the `utils` directory because it doesn't rely on `Mps` or `Mpo`. 
The class only handles the dirty work and knows nothing about the calculation going on.

# Other topics (external links)
- The utilization of the quantum number
- The definition of the model