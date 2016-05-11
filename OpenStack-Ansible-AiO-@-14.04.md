Progress
--------

**2016-05-10** Created Ubuntu 14.04 [Vagrantfile](https://github.com/MasterprojectOpenStack2016/sourcecode/blob/vagrant-trusty/multinode_installation/Vagrantfile)

**2016-05-11** Installation successful 

**Todo** Howto configure iptables for dashboard viewing on host?


Installation Steps
------------------

Steps required to install the official [openstack-ansible](https://github.com/openstack/openstack-ansible) project on Ubuntu 14.04 LTS automatically via Vagrant.

The scripts follow the [All-in-One Quick Start Guide](http://docs.openstack.org/developer/openstack-ansible/developer-docs/quickstart-aio.html) best practices.

1. Setup a fresh [Ubuntu 14.4](http://www.ubuntu.com/download/desktop).
2. Make sure you have an internet connection.
3. Install VirtualBox and Vagrant
        
        $ sudo apt-get install virtualbox
        $ sudo apt-get install vagrant
       
5. Install git and clone this repository

        $ sudo apt-get -y install git
        $ git clone https://github.com/MasterprojectOpenStack2016/sourcecode.git

6. Enter the repository and start the installation.

        $ cd sourcecode/multinode-installation
        $ vagrant up

    Vagrant then automatically creates an Ubuntu 14.04 VM and starts the OpenStack-Ansible AiO installation. This takes about 2 hours.


Administration
--------------

1. Login to the OpenStack VM
    
        $ cd folder-containing-your-Vagrantfile
        $ vagrant ssh

2. List the OpenStack LXC conatiners

        $ sudo lxc -ls

    After a successful installation NUMBER_OF_CONTAINERS should be visible and running. When the VM ist restarted the containers take up to 5 minutes.