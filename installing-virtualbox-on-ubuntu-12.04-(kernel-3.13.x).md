I have the latest hwe, trusty backport of 3.13.x on mr-0xd1 through mr-0xd10
going to install virtualbox. 

This documents the process/issues.

http://www.binarytides.com/install-virtualbox-4-3-ubuntu/

4.3 is the latest?

http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html

For precise, this is the deb, although it's better to get it thru apt-get (below
http://download.virtualbox.org/virtualbox/4.3.16/virtualbox-4.3_4.3.16-95972~Ubuntu~precise_amd64.deb
 

### Add the repo
    sudo apt-add-repository 'deb http://download.virtualbox.org/virtualbox/debian precise contrib' -y

they don't provide the source, so to avoid errors on the source during apt-get update, 
https://www.virtualbox.org/ticket/10560
remove the 'deb-src' line from your /etc/apt/sources.list. 

### Import the key

After adding the repository url, the next step is to import the keys.

    wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -

### Update the apt cache and install

Now the repository is fully setup, so move ahead to installing the package.

    sudo apt-get update
    sudo apt-get install virtualbox-4.3

http://extr3metech.wordpress.com/2012/10/25/centos-6-3-installation-in-virtual-box-with-screenshots/

6.5 isos

    wget http://mirrors.usc.edu/pub/linux/distributions/centos/6.5/isos/x86_64/CentOS-6.5-x86_64-minimal.iso

or

    wget http://mirrors.usc.edu/pub/linux/distributions/centos/6.5/isos/x86_64/CentOS-6.5-x86_64-LiveCD.iso