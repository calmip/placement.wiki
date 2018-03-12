# How to do a quick test ?

This page explains how to do a quick test to see if placement can be interesting for you. You do not need a supercomputer to execute the commands described here, just your (gnu/linux) laptop is enough !

## Configuring placement on your laptop:

Install placement as explained in INSTALL.txt, then edit the configuration file 
(`$PLACEMENT_ROOT/etc/placement.conf`) and put at the end of the file:

`laptop_hostname:    vendor1`

where laptop_hostname should be replaced by your laptop hostname.
For `placement`, your laptop is now a server with two sockets, each socket having 10 cores with hyperthreading (2 threads/core).

## First run
Imagine you want to run a job with 4 tasks, each task has 4 threads. How to place the threads on the cores ?

```
$ placement 4 4 --ascii-art
  S0-------- S1-------- 
P AAAABBBB.. CCCCDDDD..
```

## One more task ?
With 5 tasks and 4 threads, you get the following:
```
$ placement 5 4 --ascii-art
ERROR - One task is straddling two sockets ! Please lower the number of tasks/node, max is 4
```

In "scatter mode" (the default), placement does not let you put one task straddling between several sockets. 
However you can force him to do so:
```
$ placement 4 4 --ascii-art --mode=compact
  S0-------- S1-------- 
P AAAABBBBCC CCDDDDEEEE
```

In "compact mode", the socket boundaries are ignored.

## Using hyperthreading
You can add processes, even in scatter mode, if you accept using hyperthreading:
```
$ placement 5 4 --ascii-art --hyper
  S0-------- S1-------- 
P AABBCC.... DDEE...... 
L AABBCC.... DDEE......
```
Processes are grouped to let them use as few physical cores as possible.

You can group the tasks in a different way, using 4 physical cores per task and affecting two different tasks to both threads of a physical core:
```
$ placement 5 4 --ascii-art --hyper --mode=scatter_block
  S0-------- S1-------- 
P AAAAEEEE.. BBBB...... 
L CCCC...... DDDD......
```
With 8 tasks:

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

