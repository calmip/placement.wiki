# Planning the placement of your hybrid (mpi/openmp) job
The first commands described here are useful to help you choose the best placement configuration for your application.  They are "visual", and useful for the humans.

## First run
If you installed and configured placement as explained on the wiki homepage, you "are running" on a 2 18 cores sockets machine.
Imagine you want to run a job with 4 tasks, each task having 7 threads. Thus you'll use 28 cores, but which cores should be used ?
Placement may help you:

    $ placement 4 7 --ascii-art
      S0---------------- S1---------------- 
    P AAAAAAABBBBBBB.... CCCCCCCDDDDDDD.... 

## One more task ?
8 cores are not used, let's try to run 5 tasks on our server:

    $ placement 5 7 --ascii-art
    PLACEMENT_ERROR_FOUND
    PLACEMENT ERROR - One task is straddling two sockets ! Please lower the number of tasks/node, max is 4

Oups ! placement refuses to introduce one more task, because straddling two sockets is not good practice.

## Still one more task ?
However the hyperthreading is activated, so if we have 36 physical cores, we also have 72 logical cores. So, let's try with 6 tasks:

    $ placement 6 7 --ascii-art --hyper
    PLACEMENT_ERROR_FOUND
    PLACEMENT ERROR - cpus_per_task (7) => should be a multiple of threads_per_core (2)

Placement still refuses our request, but for another reason: it will try to dispatch a task between physical and logical cores, but he refuses to do this if the task has an odd number of tasks.

## One more thread per task

So, let's try with 8 threads per task:

    $ placement 6 8 --ascii-art --hyper
      S0---------------- S1---------------- 
    P AAAABBBBCCCC...... DDDDEEEEFFFF...... 
    L AAAABBBBCCCC...... DDDDEEEEFFFF...... 

Processes are grouped to use as less physical cores as possible.

## Some other placements

You can group the tasks in a different way, using 8 physical cores per task and affecting two different tasks to both core threads of a physical core:

    $ placement 6 8 --ascii-art --hyper --mode=scatter_block
      S0---------------- S1---------------- 
    P AAAAAAAAEEEEEEEE.. BBBBBBBBFFFFFFFF.. 
    L CCCCCCCC.......... DDDDDDDD.......... 

Now, back to the 4 tasks, 8 threads version. Yo can request using only the first socket:

    $ placement 4 8 --ascii-art  --mode=compact --hyper
      S0---------------- S1---------------- 
    P AAAABBBBCCCCDDDD.. .................. 
    L AAAABBBBCCCCDDDD.. .................. 

But be careful, in compact mode placement ignores the socket boundaries, so you will straddle the sockets:

    $ placement 5 8 --ascii-art --mode=compact  --hyper
      S0---------------- S1---------------- 
    P AAAABBBBCCCCDDDDEE EE................ 
    L AAAABBBBCCCCDDDDEE EE................ 

# Controlling the placement for real
Or course, the previous commands are useful to understand what will happen, but they cannot be used to really start a job. 

## Using srun (witch slurm installed)
Let's suppose you launch your jobs with ``srun`` (srun is part of the slurm job scheduler). The ``--cpu_bind`` let you describe the placement of every thread with a mask. The good news is that placement can generate the masks for you:

### The placement for humans:

    $ placement 4 7 --ascii-art  
      S0---------------- S1---------------- 
    P AAAAAAABBBBBBB.... CCCCCCCDDDDDDD.... 

### The same placement for srun:

    $ placement 4 7 
    --cpu_bind=mask_cpu:0x7f,0x3f80,0x1fc0000,0xfe000000

A mask corresponding to the wanted placement is generated for each process.

### Launching a program with a good placement
If you are used to launch your program with:

    srun my_program

You just have to write now:

    srun $(placement 4 7) my_program

## Using numactl (without slurm installed)
placement can be used also when working in without job scheduler, or with another job scheduler as slurm.

### Asking for correct reservation:
You can use placement with the command numactl. Considering the same example as above, you can ask for a numactl switch:

    $ placement 4 7 --numactl
    --physcpubind=0-6,7-13,18-24,25-31

So, you could start your program with the following command:

    $ mpirun -np 4 numactl $(placement 4 7 --numactl) my_program

This command attributes to the running program the cores you asked for in the numactl command. However, this reservation is for the complete set of threads: you cannot specify that cores 0-6 are affected to the rank 0 process, cores 7-13 are affected to the rank 1 process, etc. 

### Controlling the placement at the rank scale:
It is possible to go one step further and specify what cores each mpi process should use. The command is somewhat more complicated, because we must take care that numactl and placement should be executed by each mpi process:

    $ mpirun -np 4 bash -c 'exec numactl $(placement 4 7 --numactl --mpi_aware) my_program

The switch ``--mpi_aware`` is important here as it restricts the output to the cores used by the mpi rank. The mpi rank is detected by the environment variable. Currently only two mpi libraries are supported:
* Openmpi (the environment variable is ``OMPI_COMM_WORLD_RANK``)
* Intelmpi (the environment variable is ``PMI_RANK``)

The following snippet helps to understand what happens when ``--mpi_aware`` is specified. Here, we simulate an OpenMpi environment with a simple bash loop:

First in a nice ascii art output:

    $ for r in 0 1 2 3; do export OMPI_COMM_WORLD_RANK=$r; placement 4 7 --ascii-art --mpi_aware; done
      S0---------------- S1---------------- 
    P AAAAAAA........... .................. 

      S0---------------- S1---------------- 
    P .......AAAAAAA.... .................. 

      S0---------------- S1---------------- 
    P .................. AAAAAAA........... 

      S0---------------- S1---------------- 
    P .................. .......AAAAAAA.... 

Then with a numactl output: you can see the numactl switches placement will send to each mpi process:

    $ for r in 0 1 2 3; do export OMPI_COMM_WORLD_RANK=$r; placement 4 7 --numactl --mpi_aware; done
    --physcpubind=0-6
    --physcpubind=7-13
    --physcpubind=18-24
    --physcpubind=25-31

# Working with single process and multithreaded jobs
All jobs are not multi processes. If you job is only openMp based, you can control the placement using environment variables. placement can still be used in this case:

Suppose our program uses 30 threads and we would like to execute it on our 36-cores server. We can specify the placement of the threads using environement variables, the value of can be computed by placement:

## For the humans:

    $ placement 1 30 --ascii
      S0---------------- S1---------------- 
    P AAAAAAAAAAAAAAA... AAAAAAAAAAAAAAA... 

## For the gnu compilers:

    $ eval $(placement 1 30 --gnu_affinity)

equates to:

    $ eval export GOMP_CPU_AFFINITY="0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32"

## For the intel compilers:

    $ eval $(placement 1 30 --intel_affinity)

equates to:

    $ eval export KMP_AFFINITY="granularity=fine,explicit,proclist=[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32]"

We even can use the --verbose switch, which will produce verbose output often useful for debug:

    $ eval $(placement 1 30 --intel_affinity --verbose)

equates to:

    $ export KMP_AFFINITY="granularity=fine,explicit,proclist=[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32],verbose"

