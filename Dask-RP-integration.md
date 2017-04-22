# Introduction
[Dask](http://dask.pydata.org/en/latest/) is a parallel computing library by Continuum Analytics. It is written in pure python and offers support for NumPy and Pandas DataFrames. It provides three main execution schemes, via its schedulers:
* Multithreading
* Multiprocessing
* Distributed

Multithreading and Multiprocessing allows parallel execution on a single machine - Node or computer. The Distributed capabilities, allow execution over a different number of compute resources.

Dask, through side-projects, supports a series of Resource Managers. Through DRMMA it can submit jobs on DRMAA coplinat scheduler. It also supports YARN, EC2 and Tensorflow clusters.

## RADICAL-Pilot/Dask Comparison

![](https://docs.google.com/drawings/d/1SubvgDlLgxtoaFchCqYfgO1cbMt-bfOA8UJkO2l4v3Y/pub?w=1026&h=230)

The above figure shows what type of resource management Dask and RADICAL-Pilot supports. One of the differences is how each framework treats the computational resources. Assume that a user wants to execute a workflow over 5 compute nodes of resource X which has a SLURM scheduler. Also, assume that she has a RADICAL-Pilot script and a Dask script and initiates the execution form a login node. Thus, the client - i.e. the part that knows the dependencies of the execution - lives on the login node. Dask, as far as we know, will submit 5 separate SLURM jobs. Each job will initiate a worker process. With RP, the user can select to either submit a 5-node single job or any combination of jobs that total to 5 nodes.

Dask's scheduler can cater to adaptive loads, deploying more workers when needed and also cleaning workers when no longer necessary. Computations can be submitted to the cluster without initially creating workers. ~~Also, Dask collections make new graphs for updated computations and do not modify computations in place. It is expensive to make new copies if the task graph is very large.~~

In order to understand Dask's adaptive way of handling workload, a toy workload task graph similar to a binary tree with n levels is used. Since the task graph is computed bottom up, we should see an increase in the number of nodes utilized followed by a decrease as the workload nears completion.  
This particular workload performs progressive matrix multiplication of 16 1000x1000 matrices and as we move up the task graph the results of previous computations are used for the next steps until we obtain a single matrix. This makes sure we have data dependencies in each stage.

![](https://github.com/radical-cybertools/midas/blob/master/Dask/dask_binarytree_workflow.png)

Based on our understanding of the code, we expect to see single node jobs being submitted to the queue of the Supercomputer. In a sense the number of nodes that the Dask cluster has should look like:

![](https://github.com/radical-cybertools/midas/blob/master/Dask/executionPattern.png)

This is our expectation. We are setting up an experiment to verify this behavior.

## The question
At which level can/should RP and Dask be integrated? Should Dask be considered the workflow layer and RP the execution layer, thus being above RP in the software stack? Or should Dask be considered as an execution engine and RP to launch a Dask cluster and execute scripts, for example like we use Spark?

Assuming that the above is correct, we can start thinking of Dask as a workflow system. It already has capabilities to submit to several resource managers and - probably - adapt the parallel execution based on computational needs. The next step would be to add the distribution feature that RP can provide.
