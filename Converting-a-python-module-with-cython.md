* Modify ``setup.py`` Perhaps add a new directory containing pyx files.
 ```python
 ...
 from Cython.Build import cythonize
 extensions = [Extension('*', ['pypmc/mix_adapt/*.pyx'],
                        extra_compile_args=["-Wno-unused-but-set-variable",
                                            "-Wno-unused-function",
                                            "-O3"])
             ]
 ```
* Cython compiler directives are set globally in ``setup.py``. Change them locally as
``# cython: profile=False`` at the top of the file.
* Rename ``file.py`` to ``file.pyx``.
* Check ``variational.pyx`` as an example
* use ``locate math.pxd`` to find out which part of C stdlib is wrapped for easy use in cython
* ``cimport numpy``: numpy already wrapped, see http://docs.cython.org/src/tutorial/numpy.html for many useful details and tricks
* profile to find out slow parts, and focus on the latter
* typedef e.g. the double data type as in ``ctypedef double DTYPE_t`` for easier modification later
* Converting one method: fixed types for *all* variables used in the loop. Initialize a typed memory view from a 1D numpy member: ``DTYPE_t [:] expectation_ln_pi = self.expectation_ln_pi``. The view doesn't copy the data but changes occur in place.
* Make sure the loop variable is a ``size_t``. Then ``wraparound=False`` turns off checking for negative indices. If the memory view is index with a python object, it is very slow as usual. If the view is 2 dimensional, then only an access like ``x[i,j]`` with exactly two indices is a plain C access.


## Outsourcing cdef functions
* write identical signature into header (.pxd) and implementation (.pyx)
* need top-level import to use it in a different subpackage
  Ex: Create ``tools/_linalg.pyx``, ``tools/_linalg.pxd``. Then use function in ``mix_adapt/variational.pyx`` as ``from pypmc.tools._linalg cimport bilinear_sym``. Relative imports seem to not work.
