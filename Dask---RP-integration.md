# Introduction
[Dask](http://dask.pydata.org/en/latest/) is a parallel computing library by Continuum Analytics. It is written in pure python and offers support for NumPy and Pandas DataFrames. It provides three main execution schemes, via its schedulers:
* Multithreading
* Multiprocessing
* Distributed

Multithreading and Multiprocessing allows parallel execution on a single machine - Node or computer. The Distributed capabilities, allow execution over a different number of compute resources. 