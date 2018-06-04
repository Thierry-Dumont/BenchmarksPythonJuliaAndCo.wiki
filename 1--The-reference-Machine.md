The reference machine is _my personal_ computer:

* Processor: Intel(R) Core(TM) i5-4670 CPU @ 3.40GHz, 4 cores.
* RAM: 8 GB.
* System: Ubuntu 18-04 (LTS).
* g++: gcc version 7.3.0 (Ubuntu 7.3.0-16ubuntu3).
* Julia: Version 0.6.2 (2017-12-13 18:08 UTC).
* Python: Python 3.6.5 (default, Apr  1 2018, 05:46:30).
* Pythran: version 0.8.5.
* Numba: numba-0.38.1.

Note that the processor architecture is  _Haswell_ ,so it supports AVX2 and FMA3 instructions, which is important for some benchmarks, at least for C++ (C++ programs are compiled with -m arch=native).