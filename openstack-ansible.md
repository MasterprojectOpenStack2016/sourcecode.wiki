Write here steps required to install the official [openstack-ansible](https://github.com/openstack/openstack-ansible) project. [Quick Start Guide](http://docs.openstack.org/developer/openstack-ansible/developer-docs/quickstart-aio.html)

More or less useful logs can be found at `/openstack/log/instance-info`. The `host_info*.log` contains the last output of the installation script (information of the so far installed setup).

* **MISSING** steps from Norman and Jan at 26.04. (locale?, packages?, etc.)

* `scripts/run-playbooks.sh` failed early. Problems in executing iptable rules. Quiet install (-y) didn't fix it but commenting #71-81 helped to get further.

* Now stuck at `galera-install.yml` #99. Some pip installs. WIP