# Are your GPUs working ?
Placement may check jobs running on servers equipped with GPUs. 

## A code using the CPUs AND the GPUs
The following picture shows a general view of a hybrid code, mpi+openmp, running on the CPU and on the 4 GPUs connected to both sockets (2 GPUs connected to socket 0 and 2 GPUs connected to socket 1):

[[images/checkme-gpu1.png]]

Here we have a better view of the GPU section:

[[images/checkme-gpu2.png]]

You see that the:
* The 4 GPUs are used.
* The GPU-Use (as returned by the utility nvidia-smi) is about 35%
* 16% of the memory of each GPU is used.
* Each GPU works on 4 processes
* The GPUs work on the processes executed by the sockets they are connected to (which is a good news !)
* Each process running on the GPU consumes the same quantity of memory.

## A code running ONLY on the GPUs

Here is another pattern: this code runs exclusively on the 4 GPUS. The 4 cores of the CPUs are used here only to control the GPUS (send/receive data etc). This an mpi code, and mpi communication is done directly by the GPUs, using internal inter-GPUs links.

[[images/checkme-gpu3.png]]

Here we see that:
* The 4 GPUs are used.
* The GPU-Use (as returned by the utility nvidia-smi) is about 80-90%
* 16-19% of the memory of each GPU is used.
* Each GPU works on the 4 processes, but one of the processes uses much mode memory than the other ones. The gpu computes data on the "fat" process, but as it exchanges data with the other processes, it needs I/O buffers, thus the little quantity of memory used on the GPUs for those processes.
* The "fat" process on each GPU runs on a core of the socket the GPU is connected to. 

***
Those two examples show that placement can be used to check tha the GPUs on your servers are correctly used.


