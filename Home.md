# what is placement ?
placement is a python-written program (python3 required), you can install it on a gnu/linux based application server on an a supercalculator
placement can help you controlling and checking the placement of the threads and processes on the cores of the processor
**You do not need to be root to install placement**

## placement has two goals:
1. **Checking** the placement of processes and threads of a running job.
   You can simply see which cores your program is using, how much memory, and even have a look to the GPU use, if relevant.
2. **Controlling** the placement of a job's processes and threads running on an HPC server or cluster: 
   Before running a program, control the cores it will use.

## Installing placement for a quick test
To execute the commands explained in the page "placement control features", you do not need to install it on a real server. You can use your (gnu/linux) laptop !

### Installing for a quick test:

cd to the placement directory then:
`yes Y | ./install.sh
cd ~/placement/bin
cp placement-dist placement
chmod a+rx placement`

`placement` is a little bash script. You should edit this script, just to be sure that python is correctly called for you environment (the command is python3, however you can change it if necessary)

### Configuring placement on your laptop:

You may copy-and-paste the following:

`cd ~/placement/etc
cp placement.conf-dist placement.conf
sed --in-place -e "s/HOSTNAME/$(hostname -s)/" placement.conf
Install placement as explained in INSTALL.txt, then edit the configuration file 
(`$PLACEMENT_ROOT/etc/placement.conf`) and put at the end of the file:

`laptop_hostname:    vendor1`

where laptop_hostname should be replaced by your laptop hostname.
For `placement`, your laptop is now a server with two sockets, each socket having 10 cores with hyperthreading (2 threads/core).
