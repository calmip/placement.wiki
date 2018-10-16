# Using placement to check your running jobs
You need an HPC server or cluster. Please start a job with several processes and preferably several threads by process. If using a cluster, your job may run on a single node.

If using a server, you should be connected via ssh to your server. If using a cluster, you are generally connected to the front node: **you must be able to ssh to the compute node to check your running jobs** (this is not always obvious on a cluster).

On a cluster, you generally use a job scheduler. Placement runs out-of-the-box with the slurm job scheduler. However it is possible and not difficult to complete Placement in order to run it with other job schedulers.

## Checking my job
Let's suppose that you are running an hybrid program (mpi/openmp), with 4 tasks, 8 cores threads each.
To check the job you are currently running, you just have to type:

`placement --checkme`

placement returns the following:

[[images/checkme1.png]]

This output shows in a semi-graphical way the placement of your job:
* The first column shows letters affected to processes: there is one letter per process. This letter is also affected to the threads belonging to this process.
* The second column shows the Process Id (as shown using the commands `ps` or `top`)
* The third columns shows the Threads Id, and the threads belonging to the same process are grouped in consecutive lines.
* The other two columns symbolize both sockets. You even see the cores numbering (top of figure. Here we have 2 sockets, 18 cores each)
* The last two columns show the CPU utilization of each thread, as well as the memory used.

**NOTES:**
1.There is one line per thread, the threads belonging to the same process are grouped together.
2. The memory is displayed in percentage of the **node memory**
3. If a process has several threads, the memory displayed is the memory used **by the process**, not by the thread

## Checking my job, with process memory consumption
To check also the memory placement, type:

`placement --checkme --memory`

[[images/checkme2.png]]

The output is the same as previously shown, but a few lines are added in the bottom: they represent the distribution on both sockets of the memory used by the processes. We see that the processes A and B run on socket 0 and use for their data the memory banks connected to socket 0 also. Processes C and D run on socket 1 and use for their data the memory banks connected to soket 1. Thus the memory placement is nearly optimal (nearly, because one thread of C runs on socket 0).

## How to improve this placement ?
This is explained in the next chapter. Let's just say the you ca replace following line of your sbatch script:

`srun   ./exec_50k.x`

with:

`srun $(placement) ./exec_50k.x`

and the placement of your threads is now perfect:
* No process is straddling the sockets
* Both sockets run exactly the same number of threads

`placement --checkme --memory`

[[images/checkme3.png]]

