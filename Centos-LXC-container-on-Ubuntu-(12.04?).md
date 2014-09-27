http://www.boynux.com/lxc-centos-container-in-ubuntu/
http://www.bonusbits.com/main/HowTo:Setup_CentOS_LXC_Container_on_Ubuntu
http://en.community.dell.com/techcenter/os-applications/w/wiki/7440.lxc-containers-in-ubuntu-server-14-04-lts-part-2

Install Yum and Dependencies

        sudo apt-get install librpm2 librpmbuild2 librpmio2 librpmsign0 libsqlite0 python-rpm python-sqlite python-sqlitecachec python-support python-urlgrabber rpm rpm-common rpm2cpio yum debootstrap bridge-utils

UPDATE...the lxc-centos stuff below didn't work
with the latest lxc-templates from the lxc ppa I have, the -t centos worked.

I installed the above to ubuntu first, maybe that was necessary. maybe not, but it didn't hurt.


        lxc-create -n centos1 -t centos
  

-------------------------------------------------------------------------------------

Download lxc-centos template

        https://gist.github.com/hagix9/3514296#file-lxc-centos
        wget https://gist.githubusercontent.com/hagix9/3514296/raw/7f6bb4e291fad1dad59a49a5c02f78642bb99a45/lxc-centos


Copy template file to templates folder and enable execution

        sudo cp ./lxc-centos /usr/share/lxc/templates/
        sudo chmod +x /usr/share/lxc/templates/lxc-centos

Deploy CentOS Container

        lxc-create -n centos1 -t centos
  
 

This command will show you the bootstrap and land you at the login prompt. Can only exit by shutting down the VM

        lxc-start -n centos1

 

 
 

Login to Container

The root password is set in the lxc-centos template. The default is password. 