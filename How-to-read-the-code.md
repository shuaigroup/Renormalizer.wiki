It's a pity but currently we have little specific documentations in the codes. 
This is a gentle guide on the basic structure of the code which might be helpful if you find diving into the source overwhelming.


# Python Prerequisite

Renormalizer uses some advanced feature of Python. If you're not familiar with it, we recommend you the following resources:
- Type annotation. [PEP484](https://www.python.org/dev/peps/pep-0484/) and [a simple introduction in Chinese](https://zhuanlan.zhihu.com/p/37239021).
- Decorators. [Primer on python decorators](https://realpython.com/primer-on-python-decorators/).

The project also uses other fancy features such as f-string, which are relatively easy to understand by simple googling.

# The `Matrix` class

The `Matrix` class defined in `Renormalizer.mps.matrix` is one of the fundamental class in Renormalizer. You can think of it as a wrapper for NumPy array. 

Why is this necessary? There are a couple of reasons and the most important one is that
we want to use not only NumPy CPU array but also CuPy GPU array. 
The device of the array we wish to use (including the float point precision) is defined in `Renoarmalizer.mps.backend`.
Once they are set, every matrix created by `Matrix` will be in that device and float point precision.