http://en.wikipedia.org/wiki/LXC

(This is the same as Docker technology)

LXC (LinuX Containers) is an operating system–level virtualization method for running multiple isolated Linux systems (containers) on a single control host.

The Linux kernel comprises cgroups for resource isolation (CPU, memory, block I/O, network, etc.) that does not require starting any virtual machines. Cgroups also provides namespace isolation to completely isolate applications' view of the operating environment, including process trees, network, user ids and mounted file systems.

LXC combines cgroups and namespace support to provide an isolated environment for applications. Docker can also use LXC as one of its execution drivers, enabling image management and providing deployment services.

LXC provides operating system-level virtualization through a virtual environment that has its own process and network space, instead of creating a full-fledged virtual machine. LXC relies on the Linux kernel cgroups functionality that was released in version 2.6.24. It also relies on other kinds of namespace-isolation functionality, which were developed and integrated into the mainline Linux kernel.

## In use on 171 thru 180
Links are dropped in for additional research if curious. What is used is not exactly described at any site, so treat as research.

    https://www.digitalocean.com/community/tutorials/getting-started-with-lxc-on-an-ubuntu-13-04-vps

I use the latest backport from the developers for lxc install. I need the lxc-include functionality in the config, for network config maintenance. That wasn't in the normal ubuntu apt-get install. Here's the ppa:

This PPA contains backports of stable version of LXC for all supported Ubuntu releases.
 
http://sylvain.fankhauser.name/setting-up-lxc-containers-in-30-minutes-debian-wheezy.html

as root:

    add-apt-repository ppa:ubuntu-lxc/stable
    apt-get update
    apt-get upgrade

Note that lxc-shutdown is gone. The lxc-stop is what you want: a clean shutdown, followed by kill if that doesn't work. Has --no_kill if you want to avoid a kill.

http://man7.org/linux/man-pages/man1/lxc-stop.1.html
