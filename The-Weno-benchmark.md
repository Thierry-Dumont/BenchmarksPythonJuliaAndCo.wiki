## The Weno benchmark ##

The results obtained on the reference machine:

Computing time / Computing time in C++:

*  Ju         :  1.095
*  PyVec      :  2.620
*  Numba      :  14.24
*  Py         :  338.6

We see that:

1. only Julia competes with C++, but optimization was not so straightforward (see the Julia page on this wiki).
2. for Python, the PyVec/ version is quite fast, but is it quite far from the _naive_ implementation of Py/