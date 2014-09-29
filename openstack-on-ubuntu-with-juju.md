
### install juju
https://juju.ubuntu.com/install/


    sudo add-apt-repository ppa:juju/stable
    sudo apt-get update && sudo apt-get install juju-core

# alternatives: juju-deployer, devstack
http://astokes.org/ubuntu-openstack-installer/

Requirements

    Decent machine, tested on a machine with 8 cores, 12G ram, and 100G HDD.
    Ubuntu Trusty 14.04
    Juju 1.18.3+ (includes support for lxc fast cloning for multiple providers)
    About 30 minutes  



    sudo apt-add-repository ppa:cloud-installer/ppa
    sudo apt-get update
    sudo apt-get install cloud-installer

    sudo cloud-install