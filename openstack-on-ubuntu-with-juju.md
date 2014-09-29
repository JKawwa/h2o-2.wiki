Cribbing my notes from the ubuntu-cloud-installer pages. Please forgive. Check, for instance, 
http://ubuntu-cloud-installer.readthedocs.org/en/latest/multi-installer.guide.html

### install juju
using mr-0x9-cntr1

    ssh mr-0xd9
    lxc-stop -n cntr1
    lxc-start -n cntr1

https://juju.ubuntu.com/install

    sudo add-apt-repository ppa:juju/stable
    sudo apt-get update && sudo apt-get install juju-core

### ubuntu openstack installer

alternatives: juju-deployer, devstack

    http://astokes.org/ubuntu-openstack-installer/'

    http://astokes.org/ubuntu-openstack-installer-upcoming-ui-enhancements/

installer github page is experimental branch

    https://github.com/Ubuntu-Solutions-Engineering/cloud-installer

# multi installer guide

    http://ubuntu-cloud-installer.readthedocs.org/en/latest/multi-installer.guide.html

Requirements

    Decent machine, tested on a machine with 8 cores, 12G ram, and 100G HDD.
    Ubuntu Trusty 14.04
    Juju 1.18.3+ (includes support for lxc fast cloning for multiple providers)
    About 30 minutes  


They recommend Ubuntu Server..but I'm trying Ubuntu Desktop

    sudo apt-add-repository ppa:juju/stable
    sudo apt-add-repository ppa:maas-maintainers/stable
    sudo apt-add-repository ppa:cloud-installer/ppa

I had to update the /etc/apt/sources.list.d/cloudera-installer-ppa-precise.list
to point to the trusty repos. Hopefully they'll work? I have the trusty backport to 12.04 (hwe) so I have the 3.13 kernel even though it's 12.04
I modified to this:

    deb http://ppa.launchpad.net/cloud-installer/ppa/ubuntu trusty main
    deb-src http://ppa.launchpad.net/cloud-installer/ppa/ubuntu trusty main

actually this LXC container I'm using is just 12.04 with 3.2 kernel

So will see if this works. If not, may switch to a machine with the 3.13 kernel

    Description:	Ubuntu 12.04.5 LTS
    Codename:	precise
    Linux mr-0x9-cntr1 3.2.0-68-generic #102-Ubuntu SMP Tue Aug 12 22:02:15 UTC 2014 x86_64 x86_64 x86_64 GNU/Linux


    sudo apt-get update
    sud apt-get install cloud-installer

The installer should be run as a non-root user

    adduser kevin
    sudo cloud-install

ah. wants python3
The following packages have unmet dependencies:

     cloud-installer : Depends: python3-maasclient but it is not going to be installed
                   Depends: python3-macumba but it is not going to be installed
                   Depends: python3-oauthlib but it is not installable
                   Depends: python3-requests-oauthlib but it is not installable
                   Depends: python3-termcolor but it is not installable
                   Depends: python3-ws4py but it is not installable
                   Depends: python3:any (>= 3.3.2-2~)
                   Depends: python:any (>= 2.7.5-5~)


    root@mr-0x9-cntr1:/etc/apt# python --version
    Python 2.7.3

http://ubuntuhandbook.org/index.php/2014/05/install-python-3-3-5-or-3-4-via-ppa-in-ubuntu-14-04-12-04/

    sudo add-apt-repository ppa:fkrull/deadsnakes
    sudo apt-get update; sudo apt-get install python3.4

To set your installed python as default, run the below commands one by one (You may change python3.3 to python3.4 in the code):

    rm /usr/local/bin/python  
    ln -s /usr/local/bin/python3.4 /usr/local/bin/python

### Setting a password

When asked to set the openstack password it should be noted that this password is used throughout all openstack related services (ie Horizon login password). The only service that does not use this password is juju-gui.

To uninstall and cleanup your system run the following

    sudo cloud-install -u

