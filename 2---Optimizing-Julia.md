## Optimizing Julia programs: a combat sport. ##
On must first read [this](https://docs.julialang.org/en/stable/manual/performance-tips/), and apply all what is said.

In all the benchmarks, the main problem was with memory allocation. If the program allocates large chunks of memory, performance, as it is easy to image, will be bad.

* On must first _type_ all what can be typed, at least wher we spend computing time. Let us look for example at the module **Rando.jl** in **FeStiff**. Replace:
```
  seed::Int64
    a::Int64
    c::Int64
    m::Int64`
```
by
```   seed
    a
    c
    m
```