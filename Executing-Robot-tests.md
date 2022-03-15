## Installation and configuration

Install RobotFramework, dependencies and add-ons

```
# If pip not installed
sudo apt install python3-pip

sudo -H python3 -m pip install --ignore-installed haikunator requests robotframework robotframework-seleniumlibrary robotframework-requests robotframework-SSHLibrary robotframework-jsonlibrary progressbar pathlib testresources

# This one is needed for the Dialogs Robot library
sudo apt-get install python3-tk
```

Install yq if not installed yet.
```
sudo su -
add-apt-repository -y ppa:rmescandon/yq && apt update && apt install yq git iputils-ping ssh -y
```

Clone the `tests` OSM repository.

```
git clone http://osm.etsi.org/gerrit/osm/tests.git
```

Clone the osm-packages repository

```
git clone --recursive https://osm.etsi.org/gitlab/vnf-onboarding/osm-packages.git
```

Upload the required images

```
curl -L -o $HOME/images/xenial-server-cloudimg-amd64-disk1.img http://cloud-images.ubuntu.com/xenial/current/xenial-server-cloudimg-amd64-disk1.img 
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/images/xenial-server-cloudimg-amd64-disk1.img ubuntu16.04
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/images/xenial-server-cloudimg-amd64-disk1.img US1604

curl -L -o $HOME/images/bionic-server-cloudimg-amd64.img http://cloud-images.ubuntu.com/bionic/current/bionic-server-cloudimg-amd64.img
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/images/bionic-server-cloudimg-amd64.img ubuntu18.04

curl -L -o $HOME/images/focal-server-cloudimg-amd64.img http://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64.img
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/images/focal-server-cloudimg-amd64.img ubuntu20.04

curl -L -o $HOME/images/vyos-1.1.7-cloudinit.qcow2 https://osm-download.etsi.org/ftp/osm-6.0-six/7th-hackfest/images/vyos-1.1.7-cloudinit.qcow2
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/images/vyos-1.1.7-cloudinit.qcow2 vyos-1.1.7
```

Create, in the `tests/robot-systest`, a file called `clouds.yaml` with the appropriate contents, such as 

```
clouds:
  openstack:
    auth:
      auth_url: http://192.168.122.203/identity/v3
      project_name: test-project
      username: test-user
      password: test
      user_domain_name: default
      project_domain_name: default

```

Edit the `tests/robot-systests/envfile.rc`

```
export OSM_HOSTNAME=n2
# This is the name of the cloud to be tested in the clouds.yaml file
export OS_CLOUD=openstack
# export OS_SDNC=<OS_SDNC>
export VIM_TARGET=devstack-vim
export VIM_MGMT_NET=external
export PACKAGES_FOLDER=/home/francisco/osm-packages
export ROBOT_DEVOPS_FOLDER=/home/francisco/tests/robot-systest
export ROBOT_REPORT_FOLDER=/home/francisco/reports
# K8s_01 variables - Installation of a K8s cluster from a NS
# export IP_VM1=<JUJU_MACHINE1_IP>
# export IP_VM2=<JUJU_MACHINE2_IP>
# export IP_VM3=<JUJU_MACHINE3_IP>
# export IP_VM4=<JUJU_MACHINE4_IP>
# export IP_JUJU=<JUJU_CONTROLLER_IP>
# export JUJU_PASSWORD=<OSM_JUJU_PASSWORD> # Could be found in ~/.local/share/juju/accounts.yaml file

# This one is not in the template. Replace the value with the location of the kubeconfig file where to deploy the network services
export K8S_CREDENTIALS=/home/francisco/kube-osm.config
```

## Install charm tools

This is needed to build charms. You can follow the instructions in `https://jaas.ai/tutorials/tutorial-charm-development-part1#3-initial-setup` or, as a summary

```
sudo snap install charm --classic
sudo snap install juju --classic
mkdir -p ~/charms
mkdir -p ~/charms/layers
mkdir -p ~/charms/interfaces

# Add the following environment variables to your ~/.bashrc file:
export JUJU_REPOSITORY=$HOME/charms
export LAYER_PATH=$JUJU_REPOSITORY/layers
export INTERFACE_PATH=$JUJU_REPOSITORY/interface

source ~/.bashrc

```

## Execution

source `envfile.rc`

A single test

```
cd ~/tests/robot-systest
robot -d reports testsuite/hackfest_basic.robot
```

All tests with a specific tag

```
robot -d reports -i <tag> testsuite/
```

## Tips


### Version of yq

May be necessary to change, in `ns_lib.robot`, sentences like this one (applies to many of them)

```
yq .operationState
```

by 

```
yq e .operationState - 
```


### Manual step

Set an step for requesting user confirmation before continuing. It will display an alert window.

```
Library    Dialogs
...
Pause Execution      message=<input message here>
```

### Some wait times need to be increased

`basic_05-instantiation_parameters_in_cloud_init.robot.` 

When testing access with new password, add a configurable waiting time and increase it to 120 seconds

```
Sleep  ${ssh_up_wait_time}  Waiting ssh daemon to be up
```