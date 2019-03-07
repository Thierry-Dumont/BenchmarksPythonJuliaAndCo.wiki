Here we compare genuine implementations, but also what happens when we call library routines.

This page is under construction.

* Results on the _reference_ machine, **not using libraries:**

![Without libs](https://github.com/Thierry-Dumont/BenchmarksPythonJuliaAndCo/blob/master/Gaussian/Results/Benchmarks/kepler-nolibs.png)

* Results on the _reference_ machine, **using libraries**:


![With libs](https://github.com/Thierry-Dumont/BenchmarksPythonJuliaAndCo/blob/master/Gaussian/Results/Benchmarks/kepler-only-libs.png)

Comments: 

1- OpenBlas whas used multithreaded. So the results for C++Lib/ are largelly improved by the parallel computation on 4 cores on the _reference machine_. The same is true for JuLib/ and PyScipy/. Note that the improvement for PyScipy/ and C++Lib/ is larger than 4 for large sizes, which just shows the efficiency of OpenBlas lib (when compared with a naïve programming). This is not true for JuLib/. Why?

--- to be continued ---