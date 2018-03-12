# How to test the placement check features
You need an HPC server or cluster. Please start a job with several processes and preferably several threads by process. If using a cluster, your job may run on a single node.

**slurm** should be installed on the server, and you should have an **ssh access on the compute node** (this not always obvious on a cluster).

## Checking my job
To check the job you are currently running, you just have to type:

`placement --checkme`

placement returns the following, showing the your job is not quite correctly placed:

[[images/checkme1.png]]

This output shows in a semi-graphical way the placement of your job:
* The first column shows letters affected to processes: there is one letter/processes. This letter is also affected to the threads belonging to this process.
* The second column shows the Process Id (as shown using the commands `ps` or `top`
* The third columns shows the Threads Id, and the threads belonging to the same process are grouped in consecutive lines.
* The other two columns symbolize both sockets. You even see the cores numbering (top of figure)
* The last two columns show the CPU utilization of each thread, as well as the memory used.

## Checking my job, with process memory consumption
To check also the memory placement, type:

`placement --checkme --memory`

[[images/checkme2.png]]

The output is the same as previously shown, but a few lines are added in the bottom: they represent the distribution on both sockets of the memory used by the processes. In this particularly case, this picture is not really informational, because each process uses very few memory. 

## Checking my job, with process memory placement
It is possible to improve previous picture, showing the memory placement, i.e. how much memory consumed by the process is taken from the banks connected to socket 0 or to socket 1. of course, to get better performance processes should use memory banks of socket 0 if their threads run on socket 0, and memory banks of socket 1 if their threads run on socket 1. The following picture shows that memory placement is correct:

`placement --checkme --memory --mem_proc`

[[images/checkme3.png]]
