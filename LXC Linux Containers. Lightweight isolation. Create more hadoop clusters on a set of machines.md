http://en.wikipedia.org/wiki/LXC

(This is the same as Docker technology)

LXC (Linux Containers) is an operating system–level virtualization method for running multiple isolated Linux systems (containers) on a single control host.

The Linux kernel comprises cgroups for resource isolation (CPU, memory, block I/O, network, etc.) that does not require starting any virtual machines. Cgroups also provides namespace isolation to completely isolate applications' view of the operating environment, including process trees, network, user ids and mounted file systems.

LXC combines cgroups and namespace support to provide an isolated environment for applications. Docker can also use LXC as one of its execution drivers, enabling image management and providing deployment services.

LXC provides operating system-level virtualization through a virtual environment that has its own process and network space, instead of creating a full-fledged virtual machine. LXC relies on the Linux kernel cgroups functionality that was released in version 2.6.24. It also relies on other kinds of namespace-isolation functionality, which were developed and integrated into the mainline Linux kernel.

### clusterssh and byobu are your friends..even more so with dual monitors!
screens

    apt-get install byobu
    byobu

    apt-get install clusterssh

    clusterssh -o "-X" -l root 192.168.1.171 192.168.1.172 192.168.1.173 192.168.1.174 192.168.1.175 192.168.1.176 192.168.1.177 192.168.1.178 192.168.1.179 192.168.1.180

I typically add -X for X windows stuff. so I can get X stuff back on my local machine if needed.

byobu: nicely if you detach, you can ssh back and byobu again, and reattach to the old session.

I rarely ssh directly to the container IPs, but you can since the setup below makes them public just like any other machine


I use clusterssh to ssh to all machines, then byobu. Then I use f2 to create a new set of screens, and lxc-stop -n cntr1 and lxc-start -n cntr1 on all the machines. Then I can login. Then I have all ten of the virtual machines, and I can f3 to shift byobu to the 10 host machines

Warning: keep track of what machines you're on! It's really easy to trash the wrong machines.

All of the container machines I create, end in -cntr<n>
so 
 
    mr-0x1-cntr1

is on
    mr-0x1

### ifconfig afterwards

Here's ifconfig on the host with a running container. The lxcbr0 is left over, because I didn't delete it as described above. It doesn't hurt anyone. Note that the eth0 doesn't get the ip address, the br0 does. 

The veth* is the ethernet device for the container. 

I left in tun0 which is my vpn tunnel from home. I had to use vpnc-connect for the vpn, because the ubuntu network-manager gets disabled when it sees I modified /etc/network/interfaces, and I can't use the gui for the vpn start.  lBut with vpnc, I can vpn even with the bridged eth0.

I show all this, to show that it's robust even in a more complicated case.

    br0   Link encap:Ethernet  HWaddr d4:3d:7e:18:db:22  
          inet addr:192.168.0.34  Bcast:192.168.0.255  Mask:255.255.255.0
          inet6 addr: fe80::d63d:7eff:fe18:db22/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:72039 errors:0 dropped:0 overruns:0 frame:0
          TX packets:69758 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:29389049 (29.3 MB)  TX bytes:7516679 (7.5 MB)

    eth0  Link encap:Ethernet  HWaddr d4:3d:7e:18:db:22  
          inet6 addr: fe80::d63d:7eff:fe18:db22/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:72204 errors:0 dropped:0 overruns:0 frame:0
          TX packets:69793 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:30413439 (30.4 MB)  TX bytes:7547560 (7.5 MB)

    lo    Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:6365 errors:0 dropped:0 overruns:0 frame:0
          TX packets:6365 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:389244 (389.2 KB)  TX bytes:389244 (389.2 KB)

    lxcbr0 Link encap:Ethernet  HWaddr 2e:2c:9c:54:39:a3  
          inet addr:10.0.3.1  Bcast:10.0.3.255  Mask:255.255.255.0
          inet6 addr: fe80::2c2c:9cff:fe54:39a3/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:137 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:23620 (23.6 KB)

    tun0  Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  
          inet addr:192.168.1.226  P-t-P:192.168.1.226  Mask:255.255.255.255
          UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1412  Metric:1
          RX packets:8066 errors:0 dropped:0 overruns:0 frame:0
          TX packets:8563 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:500 
          RX bytes:1319129 (1.3 MB)  TX bytes:528695 (528.6 KB)


    vethL7EZtF Link encap:Ethernet  HWaddr fa:8f:c0:f6:36:f7  
          inet6 addr: fe80::f88f:c0ff:fef6:36f7/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:26 errors:0 dropped:0 overruns:0 frame:0
          TX packets:40 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:2616 (2.6 KB)  TX bytes:6319 (6.3 KB)

### In use on 171 thru 180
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

    apt-get install lxc lxctl bridge-utils lxc-templates

lxctl and lxc-templates might not be needed. I believe the above installs the lxc web panel. nothing extra needed for that if you want to use (I don't)


To check:

    lxc-checkconfig

Turn off the default NAT, since we're going to expose the IPs as public
http://bj0z.wordpress.com/2011/08/19/howto-build-a-base-lxc-container-in-ubuntu-11-04/

edit the file: /etc/default/lxc and change 

    USE_LXC_BRIDGE="TRUE" 

to 

    USE_LXC_BRIDGE="FALSE" 

and restart lxc? (reboot?)

On a running system, after you've done everything below, you can remove the lxcbr0 bridge (unused) if you forget this step (although it will be recreated if you don't do the above, on reboot?)

The bridge-utils package provides the brctl and bridge_ports extenstion to /etc/network interfaces

    apt-get install bridge-utils


Some say libvirt should be used instead, because of suspected bug in bridge-utils when used with some other VM environments? I've not had any issues with bridge-utils, and don't have another VM environment.

Removing existing lxcbr0 bridge (not critical)

    ip link set lxcbr0 down
    brctl delbr lxcbr0 

Before booting a new kernel, you can check its configuration

     CONFIG=/path/to/config /usr/bin/lxc-checkconfig

### Pointing to another place for the created lxc files

https://help.ubuntu.com/12.04/serverguide/lxc.html

I have /home2 on 171-175 and /home3 on 176-180 partitioned for use by lxc
It's just normal filesystem so visible from the host. It's not like the hidden mapr partitions.

I replace the normal lxc directories with symbolic links:
could make it home3 and sit on home2 but that can be confusing and create hidden files if home2 isn't mounted

    NEWDIR=home2
    sudo mkdir /$NEWDIR/lxclib /$NEWDIR/lxccache

    NEWDIR=home3
    sudo mkdir /$NEWDIR/lxclib /$NEWDIR/lxccache

    # don't do these if the directories already exist above! assume these links were created
    sudo rm -rf /var/lib/lxc /var/cache/lxc
    sudo ln -s /$NEWDIR/lxclib /var/lib/lxc
    sudo ln -s /$NEWDIR/lxccache /var/cache/lxc


### Cloning containers
 
For rapid provisioning, you may wish to customize a canonical container according to your needs and then make multiple copies of it. This can be done with the lxc-clone program. Given an existing container called C1, a new container called C2 can be created using

    # but I have to hardwire the IP's correctly? and hostname maybe
    sudo lxc-clone -o C1 -n C2

    # lxc-include used for having separate file for network configuration. means easier copying/cloning

My current setup only requires /etc/hostname to be changed (because it wants to be globally unique) and the my_cntr1_network file to be modified with ip/mac info. The mac info is randomly generated on a lxc-create, and should use that on into the my_cntr1_network (cut it out)


as root:

    cd /var/lib/lxc
    lxc-create -n cntr1 -t ubuntu
    cd cntr1
    # edit config. Cut/save these lines out to ../my_cntr1_network. Make it one dir above so not lost if lxc-destroy

    # Network configuration. first 3 lines are unique. kbn 9/9/14
    lxc.utsname = mr-0x10-cntr1
    lxc.network.type = veth
    lxc.network.link = br0
    lxc.network.hwaddr = 00:16:3e:8d:77:2b
    lxc.network.ipv4 = 192.168.1.120/24
    lxc.network.ipv4.gateway = auto
    # up should be last 
    lxc.network.flags = up

then add this to cntr1/config (remember you have the latest lxc installed via ppa, to use lxc-include)
    
    lxc-include = /var/lib/lxc/my_cntr1_network

None of the above network lines should be in the cntr1 config. (it actually points  to a common config with a lxc-include too! (if you did lxc-create after you installed the latest lxc)

Host eth0 is changed to be a bridge. I had problems adding a separate bridge, requires NAT forwarding and maybe promiscious mode, which has performance issues? This seems robust (tried on both 12.04 LTS and hwe trusty (kernel 3.2 and 3.13)

edit /etc/network/interfaces on host. Best to reboot after, but /etc/init.d/networking restart sometimes is enough.

    auto eth0
    iface eth0 inet manual

    auto br0
    iface br0 inet static
        bridge_ports eth0
        bridge_fd 0
        bridge_maxwait 0
        bridge_stp off

        address 192.168.1.180
        netmask 255.255.255.0
        network 192.168.1.0
        broadcast 192.168.1.255
        gateway 192.168.1.1
        dns-nameservers 192.168.1.200

Heads up: if you do this on your home machine, the network-manager won't be usable anymore, so you can't start vpn with it. I installed vpnc which is nice, and use vpnc-connect and vpnc-disconnect. So at home I can test LXC and still have a VPN connected, even though network-manager disables itself because it saw /etc/network/interfaces was in use (the default Ubuntu /etc/NetworkManager/NetworkManager.conf has managed=true)

The 0xdata machines have static ips, and network-manager removed

     apt-get purge network-manager


some of that might be okay with default settings, but I include all for clarity.

    eth0      Link encap:Ethernet  HWaddr d4:3d:7e:32:37:19
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
              RX packets:13199914 errors:0 dropped:26596 overruns:0 frame:0
              TX packets:10248714 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:1000
              RX bytes:7342008224 (7.3 GB)  TX bytes:5986244972 (5.9 GB)

    lo        Link encap:Local Loopback
              inet addr:127.0.0.1  Mask:255.0.0.0
              inet6 addr: ::1/128 Scope:Host
              UP LOOPBACK RUNNING  MTU:65536  Metric:1
              RX packets:7529522 errors:0 dropped:0 overruns:0 frame:0
              TX packets:7529522 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:6793825871 (6.7 GB)  TX bytes:6793825871 (6.7 GB)

    lxcbr0    Link encap:Ethernet  HWaddr 00:00:00:00:00:00
              inet addr:10.0.3.1  Bcast:10.0.3.255  Mask:255.255.255.0
              inet6 addr: fe80::8459:b3ff:fedb:ab84/64 Scope:Link
              UP BROADCAST MULTICAST  MTU:1500  Metric:1
              RX packets:26 errors:0 dropped:0 overruns:0 frame:0
              TX packets:205 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:2504 (2.5 KB)  TX bytes:32536 (32.5 KB)

    veth3TOY0D Link encap:Ethernet  HWaddr fe:f5:9a:a6:c9:25
              inet6 addr: fe80::fcf5:9aff:fea6:c925/64 Scope:Link
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
              RX packets:6352989 errors:0 dropped:0 overruns:0 frame:0
              TX packets:8389488 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:1000
              RX bytes:1442535306 (1.4 GB)  TX bytes:5001986154 (5.0 GB)

### What to change when you log into the container
The containers /etc/network/interfaces  looks like this..leave it with dhcp. It will get the static ip from the lxc config but get the dns server (192.168.1.200) from dhcp


    auto lo
    iface lo inet loopback

    auto eth0
    iface eth0 inet manual

i sudo sh, use passwd to give root a password. 

Install hava with ppa
per http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer


htop

    apt-get install htop

### LXC create/start/stop

    lxc-create -n cntr1 -t ubuntu

    lxc-start -n cntr1

    lxc-stop -n cntr1

I never use this console attach

    lxc-console -n cntr1

### LXC web panel (I don't use)

open broswer

http://localhost:5000
username :  admin
password admin

web panel config file :  /srv/lwp/lwp.conf


### Make the lxc containers startup automatically at host boot
To make a container autostart, you simply need to symlink its config file into the /etc/lxc/auto directory:

(I've not checked whether they really restart on reboot with this)

    # with the new lxc, have to create the auto directory?
    mkdir /etc/lxc/auto
    ln -s /var/lib/lxc/cntr1/config /etc/lxc/auto/cntr1.conf

