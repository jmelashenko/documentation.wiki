To remove old unused linux kernels in Ubuntu, do the following:

`cd /boot`

Then list the linux kernels contained in the /boot directory

`uname -r`  This lists the currently running kernel.  DO NOT DELETE THIS KERNEL.  Leave this kernel and the kernel directly before it.  Safe to delete preceding kernels.

`dpkg --list | grep linux-image`will also list the kernels present in /boot.

This will list all kernels. To delete these old kernels, run the following command:
`sudo apt-get purge linux-image-x.x.x.x-generic `

It is likely that you have to run the following to fix any partial or unsuccessful installs.

`apt-get -f install`

`sudo apt-get autoremove`will remove all unused kernels.

