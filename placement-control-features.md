# Planning the placement of your job
The first commands described here are useful to help you choose the best placement configuration for your application.  The are "visual", and useful for the humans.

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

But be careful, in compact mode placement ignores the socket boundaries, so you will be able to straadle both sockets:

    $ placement 5 8 --ascii-art --mode=compact  --hyper
      S0---------------- S1---------------- 
    P AAAABBBBCCCCDDDDEE EE................ 
    L AAAABBBBCCCCDDDDEE EE................ 

Leaving the compact mode may be a better choice in this case:

    $ placement 5 8 --ascii-art   --hyper
      S0---------------- S1---------------- 
    P AAAABBBBCCCC...... DDDDEEEE.......... 
    L AAAABBBBCCCC...... DDDDEEEE.......... 







**WORK IN PROGRESS !!!**






```
$ placement 8 4 --ascii-art --hyper --mode=scatter_block
  S0-------- S1-------- 
P AAAAEEEE.. BBBBFFFF..
L CCCCGGGG.. DDDDHHHH..
```
In compact mode, we try to minimize the number of sockets used:
```
$ placement 5 4 --ascii-art --hyper --mode=compact
  S0-------- S1-------- 
P AABBCCDDEE .......... 
L AABBCCDDEE .......... 
```
In compact mode, you can also consider that the hyperthreading is just an economic way of getting ore cores, without bothering about distinction between logical versus physical cores:

```
$ placement 6 4 --ascii-art --hyper --mode=compact --hyper_as
  S0-------- S1-------- 
P AAAABBBBCC FFFF...... 
L CCDDDDEEEE .......... 
``` 
## Controlling the placement when launching jobs
Or course, the previous commands are useful to understand what will happen, but they cannot be used to really start a job. Let's suppose that your want to run a job with 8 tasks, 4 threads/task, in scatter (default) mode.

### Using srun
srun is a program belonging to slurm, it is used to launch programs:
```
$ placement 8 4 --srun
--cpu_bind=mask_cpu:0x300003,0xc0000c,0x3000030,0xc0000c0,0xc0000c00,0x300003000,0xc0000c000,0x3000030000
```
Launching the program with the correct srun option is thus as easy as:
```srun $(placement 8 4 --srun) my_program```

### Using numactl
```
$ placement 8 4 --numactl
--physcpubind=0-1,20-21,2-3,22-23,4-5,24-25,6-7,26-27,10-11,30-31,12-13,32-33,14-15,34-35,16-17,36-37
```
This time launching the program is wirtten as follows:
```numactl $(placement 8 4 --numactl) my_program```

