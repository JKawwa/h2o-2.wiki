Cribbing my notes from the ubuntu-cloud-installer pages. Please forgive. 

Check, for instance, 
http://ubuntu-cloud-installer.readthedocs.org/en/latest/multi-installer.guide.html

This method requires ubuntu 14.04 (trusty) so am trying to do that with a container on 12.04 (precise)


I have some LXC containers with both kernel 3.2 and kernel 3.13 underneath (both ubuntu 12.04 but the 3.13 is the hwe update)

Apparently I can create a container with a specify trusty release. even on the 3.2 kernel and it thinks it's ubuntu 14.04

And I didn't know you can snapshot containers. Maybe useful for debug.



### create ubuntu 14.04 container

    # to make a trusty ubuntu
    sudo lxc-create -t download -n trusty1 -- --dist ubuntu --release trusty --arch amd64


### Take snapshot of a container

It’s also possible to take snapshot of a container. To take snapshot of the container ubuntu01, enter the following command:

    lxc-stop -n ubuntu01
    lxc-snapshot -n ubuntu01

Sample output:

    lxc-snapshot -n ubuntu01
        Snapshot of directory-backed container requested.
        Making a copy-clone.  If you do want snapshots, then please create an aufs or overlayfs clone first, snapshot that lxc_container: and keep the original container pristine.

The snapshots will be stored in /var/lib/lxcsnaps/ directory of your original host computer.

    ls /var/lib/lxcsnaps/
    ubuntu01

Restoring Snapshots

To restore a container from the snapshot, use the following command.

    lxc-snapshot -n ubuntu01 -r snap0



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

or cloud-installer experimental

    sudo apt-add-repository ppa:cloud-installer/experimental
 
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

### Openstack install

I went back to having the default use of lxcbr0 in the container, and whatever dhcp it uses for the local network. Openstack seems to want dchp and a local network by default. It actually tries to modify the host /etc/network/interfaces if you say you want things visible when you get to that prompt. Don't do for now..just assume we want a openstack that only sees itself and is bridged thru the host with lxcbr0

#### Check the container ifconfig and whether you can ping out beforehand
root@trusty1:~# ping mr-0x1
PING mr-0x1 (172.16.2.171) 56(84) bytes of data.
64 bytes from mr-0x1.0xdata.loc (172.16.2.171): icmp_seq=1 ttl=63 time=16.0 ms
64 bytes from mr-0x1.0xdata.loc (172.16.2.171): icmp_seq=2 ttl=63 time=140 ms
64 bytes from mr-0x1.0xdata.loc (172.16.2.171): icmp_seq=3 ttl=63 time=69.0 ms
64 bytes from mr-0x1.0xdata.loc (172.16.2.171): icmp_seq=4 ttl=63 time=103 ms
^C
--- mr-0x1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 16.046/82.311/140.489/45.846 ms
root@trusty1:~# ifconfig
eth0      Link encap:Ethernet  HWaddr 00:16:3e:9a:1c:d0  
          inet addr:10.0.3.68  Bcast:10.0.3.255  Mask:255.255.255.0
          inet6 addr: fe80::216:3eff:fe9a:1cd0/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:19793 errors:0 dropped:0 overruns:0 frame:0
          TX packets:11162 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:29246567 (29.2 MB)  TX bytes:786539 (786.5 KB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 


##### install

    sudo apt-get update
    sud apt-get install cloud-installer

The installer should be run as a non-root user

    adduser kevin
    su - kevin
    sudo cloud-install

### Ignore this section. Was trying to hack python3/2.7 on a 12.04 system. Don't do. Just get 14.04 on the container
ah. wants python3 and python > 2.7. No way around this. have to install ubuntu 14.04 in my container. kernel is 3.13 from trusty, so that's good..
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

or maybe /usr/bin

    rm /usr/bin/python  
    ln -s /usr/bin/python3.4 /usr/bin/python

### Setting a openstack password

When asked to set the openstack password it should be noted that this password is used throughout all openstack related services (ie Horizon login password). The only service that does not use this password is juju-gui.

### Uninstall

To uninstall and cleanup your system run the following

    sudo cloud-install -u

### kvm support within a lxc container?

This is needed to get the openstack install inside the container.
Note we're just editting (adding) to the rc.local for the container. Can do this manually (which is probably safer for not corrupting any current contents)

Adam says:
Create the necessary character files for kvm support within lxc via mknod, also persist them through reboots.
(translated to my cntr1)

do this on the host or rc.local in the container
Use the right container name if not trusty1

    cat <<-EOF | sudo tee /var/lib/lxc/trusty1/rootfs/etc/rc.local
    #!/bin/sh
    mkdir -p /dev/net || true
    mknod /dev/kvm c 10 232
    mknod /dev/net/tun c 10 200
    exit 0
    EOF

Just to give a more visual representation of the setup:
LXC's within LXC?

install this in the container

    apt-get install -qyf libvirt-bin uvtool uvtool-libvirt software-properties-common

ubuntu user should be group libvirtd

    usermod -a -G libvirtd ubuntu

    Baremetal Machine
    - LXC Container
      - Runs juju bootstrap agent
      - KVM (machine 1)
        - Houses a bunch of LXC's for the openstack services
      - KVM (machine 2)
        - Houses nova-compute
      - KVM (machine 3)
        - Houses quantum-gateway

### Decided to enable the dns (also to switch to lxcbr0 instead of br0 for the container to host)
  

Uncomment this line /etc/default/lxc-net

    #LXC_DHCP_CONFILE=/etc/lxc/dnsmasq.conf

stop all containers, restart lxc-net:

    service lxc-net restart

Configure ip addresses in /etc/lxc/dnsmasq.conf

    dhcp-host={NAME},10.0.3.2

where {NAME} is the name of your LXC container:

    /var/lib/lxc/{NAME}

