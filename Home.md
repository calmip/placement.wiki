# How to do a quick test ?

This page explains how to do a quick test to see if placement can be interesting for you. You do not need to have a supercomputer to test placement, just your (gnu/linux) laptop is enough !

## Configuring placement on your laptop:

Install placement as explained in the INSTALL.txt, then edit the configuration file 
(`$PLACEMENT_ROOT/etc/placement.conf`) and put at the end of the file:
`laptop_hostname:    vendor1`
where laptop_hostname should be replaced by your laptop hostname.
For `placement`, your laptop is now a server with two sockets, each socket having 10 cores with hyperthreading (2 threads/core).

## First run
Imagine you want to run a job with 4 processes, each process has 4 threads. How to place the threads on the cores ?

```# placement 4 4 --ascii-art
  S0-------- S1-------- 
P AAAABBBB.. CCCCDDDD..```

## One more process ?
With 5 processes and 4 threads, you get the following:
```# placement 5 4 --ascii-art
ERROR - One task is straddling two sockets ! Please lower the number of tasks/node, max is 4```

In "scatter mode" (the default), placement does not let you put one process straddling between several sockets. However you can force him to do so:
```# placement 4 4 --ascii-art --mode=compact
  S0-------- S1-------- 
P AAAABBBBCC CCDDDDEEEE```

In "compact mode", the socket boundaries are ignored.

## Using hyperthreading
You can add processes, even in scatter mode, if you accept using hyperthreading:
```# placement 5 4 --ascii-art --hyper
  S0-------- S1-------- 
P AABBCC.... DDEE...... 
L AABBCC.... DDEE......```

Processes are 

If you are used to cores numerotation, the following may be useful too:

# placement 4 4 --human
[ 0 1 2 3 ]
[ 4 5 6 7 ]
[ 10 11 12 13 ]
[ 14 15 16 17 ]

If you want to use hyperthreading, the following is for you:

# placement 4 4 --ascii-art --hyper
  S0-------- S1-------- 
P AABB...... CCDD...... 
L AABB...... CCDD...... 

The threads can be distributed in another way:

# placement 4 4 --ascii --mode=scatter_block --hyper
  S0-------- S1-------- 
P AAAA...... BBBB...... 
L CCCC...... DDDD...... 

Or even like this:

# placement 4 4 --ascii --mode=compact --hyper
  S0-------- S1-------- 
P AABBCCDD.. .......... 
L AABBCCDD.. .......... 

or like that:

# placement 4 4 --ascii --mode=compact 
  S0-------- S1-------- 
P AAAABBBBCC CCDDDD.... 

Please have a look to the switches --mode, --hyper, --hyper_as_physical

To use a given configuration in your script, you just have to replace --ascii-art or --human with --srun 
and call srun with placement. Here, we chose the second configuration:

srun $(placement 4 4 --srun --hyper) my_executable

This will generate and execute the awful command:

srun --cpu_bind=mask_cpu:0x300003,0xc0000c,0xc0000c00,0x300003000 my_executable
