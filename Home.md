# what is `placement` ?
`placement` is a python program (python3 required), you can install it on a gnu/linux based application server on an a supercalculator. `placement` can help you controlling and checking the placement of the threads and processes on the cores of the processor

**You do not need to be root to install `placement`**

## `placement` has two goals:
1. **Checking** the placement of processes and threads of a running job.
   You can simply see which cores your program is using, how much memory, and even have a look to the GPU use, if relevant.
2. **Controlling** the placement of a job's processes and threads running on an HPC server or cluster: 
   Before running a program, control the cores it will use.

## Installing `placement` for a quick test
To execute the commands explained in the page "`placement` control features", you do not need to install it on a real server. You can use your (gnu/linux) laptop !

### Installing for a quick test:

Change to the directory where you extracted `placement`, then:

    $ yes Y | ./install.sh
    $ cd ~/placement/bin
    $ cp placement-dist placement
    $ chmod a+rx placement

the file `placement` is a little bash script, it setups the environment and calls the python program. You should view and if necessary edit this script, just to be sure that python is correctly called for you environment (the default command is `python3`, however you can change it if necessary)

### Configuring placement on your laptop:
You may copy-and-paste the following:

    $ cd ~/placement/etc
    $ cp placement.conf-dist placement.conf
    $ sed --in-place -e "s/HOSTNAME/$(hostname -s)/" placement.conf

### Calling placement
To be able to call `placement` conveniently, the easiest is to soft-link it from a directory in the path.
If the directory `~/bin` is in your path, you could then do:

    $ cd ~/bin
    $ ln -s ../placement/bin/placement

### Verifying that everything is OK
Just try this:

    $ placement --hardware
    Current architecture = readthedoc (2 sockets/node, 18 cores/socket, 2 threads/core (hyperthreading on), 32768 Mb/socket, EXCLUSIVE)

NOTE: As we are using a "fake" server, the result should be exactly what is shown above. ie your fake server really has 2 sockets, 18 cores each,  and 32 Gb memory

### Reading the doc:
Of course, everything is in this wiki.... but you have also inline documentation:

Asking for quick help:

    $ placement --help

Reading the documentation, it is more or less equivalent to the wiki:

    $ placement --documentation | less --raw

Reading the documentation from section 4:

    $ placement --documentation 4 | less --raw

## Uninstalling `placement`
To uninstall `placement`, you just have to remove the soft link and the directory:

    rm ~/bin/placement
    rm -rf ~/placement

# Contributing to `placement`
Even if placement can be used in a production context, it is also a "work in progress". Every contribution will be welcomed !

We need contributors for adding support for more job schedulers (only slurm is supported yet). We need also contributors for adding support for more processors: only processors with 2 threads/core are supported yet...

Do not hesitate to contact us if you are interested !