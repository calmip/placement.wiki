This page is useful for installing `placement` on a server, or on a HPC cluster. If you just want to install `placement` on your laptop to fast tests, read this wiki Home page

# Installing `placement`
`placement` can be installed in any directory. It can be installed just for your use, or if you are an admin it can be installed for everybody. Even if not recommended, `placement` can be installed in the extract directory.

## Installing `placement` for your own use

    $ ./install.sh 
    placement will be installed inside the directory:  /home/myhome/placement
    Are you OK (Y/N) ?Y
    Now installing placement...

    Found numastat = /usr/bin/numastat
    Found squeue   = /usr/bin/squeue
    Found nodeset  = /usr/bin/nodeset
    Found clush    = /usr/bin/clush

    ===========================
    That's all for me, folks ! 
    ===========================
    Now, you should do: 
         cd /home/myhome/placement/bin
         cp placement-dist placement
         chmod a+rx placement
         edit placement to be sure all is OK (the python version for example)

         cd /home/myhome/placement/etc
         cp placement.conf-dist placement.conf
         edit /home/myhome/placement/etc/placement.conf to configure placement

The directory `/home/myhome/placement` will be created if necessary.

## Installing `placement` for everybody
The process is exactly the same, just specify the directory name:

    ./install.sh /usr/local
    placement will be installed inside the directory:  /usr/local/placement
    Are you OK (Y/N) ?

The directory `/usr/local/placement` will be created if necessary.

# Configuring `placement`:
After installation placement must be configured. This is done in two steps:

## Configuring the call script:

Go to the `placement` bin directory and create the executable script:

    $ cd .../placement/bin
    $ cp -a placement-dist placement

Edit the `placement` script, and modify it if necessary. The only modification you could have to do is to change this line:

    # The python executable
    export PLACEMENT_PYTHON=python3

May be `python3` is not the correct command to call python on your machine, may be you have to start a new environment, etc.

## Configuring `placement.conf`
Go now to the `placement` `etc directory`, and create a new `placement.conf` file:

    $ cd .../placement/etc
    $ cp -a placement-dist.conf placement.conf

`placement.conf` contains the description of your cluster or server, so you must edit the file and modify it yourself. The file contains two sections:

### First section: specifying the architecture.
The first section is used to describe the machines you have. If your cluster is perfectly homogeneous, you will have only one entry in this section. If you have two node types, you'll have two entries, etc.

You must choose a name for the section (my_vendor), then you describe the architecture my_vendor:

    [my_vendor]
    SOCKETS_PER_NODE : 2
    CORES_PER_SOCKET : 8
    HYPERTHREADING   : True
    THREADS_PER_CORE : 2
    MEM_PER_SOCKET   : 32000
    IS_SHARE         : False
    ADDRESSING       : Numactl

Then you describe the architecture my_vendor:

* **SOCKETS_PER_NODE**: the number of sockets in the node (often 2)
* **CORES_PER_SOCKET**: The number of physical cores in each socket
* **HYPERTHREADING**: True/False True if hyperthreading is activated on this node
* **THREADS_PER_CORE**: The number of threads when hyperthreading is activated. **Only 1 or 2 threads are supported yet**
* **MEM_PER_SOCKET**: The quantity (in Mb) of memory divided by the number of sockets: we consider that each sockets is connected to some memory banks, and that each socket is connected to the same total memory size
* **IS_SHARE**: True/False **Only False is supported yet !** 
* **ADDRESSING**: Numactl is the only supported value if this optional parameter is specified. See under for the details

#### ADDRESSING:
The cores numbering scheme differs between vendors. The numbering scheme is shown by the command:
    $ numactl --hardware

Let's suppose we have a machine with 2 sockets, 8 cores each, hyperthreading activated:
there are several numbering schemes, as shown here (only some lines are shown):

**Scheme n°1:**

    $ numactl --hardware
    ...
    node 0 cpus: 0 1 2 3 4 5 6 7 16 17 18 19 20 21 22 23
    ...
    node 1 cpus: 8 9 10 11 12 13 14 15 24 25 26 27 28 29 30 31
    ...

**Scheme n°2:**

    $ numactl --hardware
    ...
    node 0 cpus: 0 2 4 6 8 10 12 14 16 18 20 22 24 26 28 30
    ...
    node 1 cpus: 1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31
    ...

If the parameter `ADDRESSING: numactl` is specified, `placement` will execute during its initialization step `numactl --hardware` to know the numbering scheme. If this parameter is not specified, it is supposed that the cores numbering obey to the scheme n°1. 

### Second section: affecting the nodes to their architectures
In this section, we declare the nodes (from their names) and tell placement what is their architecture.

As in a hpc cluster you generally have a lot of homogeneous nodes, we declare their names in a very concise way:

    node[1-100] means node0, node1, ..., node10, ..., node100
    node[001-100] means node001, node002, ...

So the section will look like:

    [hosts]
    node[1-100]: my_vendor
    node[101-110]: another_vendor

The names my_vendor, another_vendor, etc. should reflect the architectures declared in the first section.

# Upgrading `placement`
To upgrade `placement`, simply install it again. The files: `bin/placement` and `etc/placement.conf` will **not** be overwritten by the installation script, so that your configuration is kept intact.



