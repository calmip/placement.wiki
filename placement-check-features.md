# Using placement to check your running jobs
You need an HPC server or cluster. Please start a job with several processes and preferably several threads by process. If using a cluster, your job may run on a single node.

If using a server, you should be connected via ssh to your server. If using a cluster, you are generally connected to the front node: **you must be able to ssh to the compute node to check your running jobs** (this is not always obvious on a cluster).

On a cluster, you generally use a job scheduler. Placement runs out-of-the-box with the slurm job scheduler. However it is possible and not difficult to complete Placement in order to run it with other job schedulers.

## Checking my job
Let's suppose that you are running an hybrid program (mpi/openmp), with 4 tasks, 8 cores threads each.
To check the job you are currently running, you just have to type:

`placement --checkme`

placement returns the following:file:///home/manu/TMP/checkme1.png


[[images/checkme1.png]]


This output shows in a semi-graphical way the placement of your job:
* The first column shows letters affected to processes: there is one letter/process. This letter is also affected to the threads belonging to this process.
* The second column shows the Process Id (as shown using the commands `ps` or `top`
* The third columns shows the Threads Id, and the threads belonging to the same process are grouped in consecutive lines.
* The other two columns symbolize both sockets. You even see the cores numbering (top of figure)
* The last two columns show the CPU utilization of each thread, as well as the memory used.
There is one line/thread, the threads belonging to the same process are grouped together.

Furthermore, placement warns you about several tasks overlapping, i.e. several tasks (or processes) use the same cores. You see here that the CPU utilization is not very good (< 50%), as each CPU is shared by two processes.

## Checking my job, with process memory consumption
To check also the memory placement, type:

`placement --checkme --memory`

[[images/checkme2.png]]

The output is the same as previously shown, but a few lines are added in the bottom: they represent the distribution on both sockets of the memory used by the processes. In this particularly case, this picture is not really informational, because each process uses very few memory. 

## Checking my job, with process memory placement
It is possible to improve previous picture, showing the memory placement, i.e. how much memory consumed by the process is taken from the banks connected to socket 0 or to socket 1. of course, to get better performance processes should use memory banks of socket 0 if their threads run on socket 0, and memory banks of socket 1 if their threads run on socket 1. The following picture shows that memory placement also is far from optimal:

`placement --checkme --memory --mem_proc`

[[images/checkme3.png]]

## How to improve this placement ?
The job was ran using slurm, the last line of the sbatch script is:

`srun   ./exec_50k.x`

If you replace this line by this one:

`srun $(placement) ./exec_50k.x`

and if you call placement again to check:

`placement --checkme --memory --check_proc`

you get:

[[images/checkme4.png]]

showing this time a correct placement. This is a really success story, as in the first case your job lasted **122s**, and in the last case it lasted **78s**, leading thus to **a 36% improvement !**