Steps required to install the official [openstack-ansible](https://github.com/openstack/openstack-ansible) project on Ubuntu 16.04 LTS. 

[All-in-One Quick Start Guide](http://docs.openstack.org/developer/openstack-ansible/developer-docs/quickstart-aio.html)

More or less useful logs can be found at `/openstack/log/instance-info`. The `host_info*.log` contains the most recent output of the installation script (information on setup progress).

## Workarounds

**Ansible Package for Ubuntu 16.04 is not available** as described [here](https://github.com/ansible/ansible/issues/15524). 
`W: The repository 'http://ppa.launchpad.net/ansible/ansible/ubuntu xenial Release' does not have a Release file.`
Fix: Use the Ubuntu software administration to change distribution for the repository from xenial to wily.



* `scripts/run-playbooks.sh` failed early (see [bug report](https://bugs.launchpad.net/openstack-ansible/+bug/1572449). Problems in executing iptable rules. Quiet install (-y) didn't fix it but commenting #71-81 helped to get further.

* Now stuck at `galera-install.yml` #99. Some pip installs. WIP