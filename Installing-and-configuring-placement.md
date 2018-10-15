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
