The actions here are to be executed in any machine with access to n3, to be used as client workstation. For instance, the host computer on which both VM (n2 and n3) are running.

## Get the environment file for admin in Openstack

Access the Openstack dashboard in `http://n3` from the host machine

Go to the "admin" project, download the .rc file for "admin" and save it in the home directory in n2 as `admin-devstack.rc`.

In old versions it is needed to comment out the line with OS_REGION_NAME

## Install the Openstack client

`sudo apt-get install python3-openstackclient`

Check the installation.

```
source admin-devstack.rc
openstack network list
```

## Enable DHCP in the external network if not done already

```
network_id=$(openstack network list|grep external|cut -d " " -f 2)
# But this is easier
# if subnetwork_id has two items, select the one for IPv4 only
subnetwork_id=$(openstack network show -f value -c subnets $network_id)
openstack subnet set --dhcp $subnetwork_id
```

## Setup the test user

Still as the admin user, create another user called `test-user` in a new project called `test-project`, having there the role `admin`.

```
openstack project create --description a-test-project test-project
openstack user create --project test-project --password test test-user
openstack role add --project test-project --user test-user admin
```
Access the Openstack dashboard in `http://n3` from the host machine, now using the test user credentials `test-user:test`

Download the .rc file for "test-user" and save it in the home directory as `test-devstack.rc` (Comment OS_REGION_NAME if 
there are errors)

Source `test-devstack.rc`. The following is done by the `osm-test/scripts/devstack-setup-test.sh`

```
# Update the quota for the number of instances
test_project=$(openstack project show -f value -c id test-project)
openstack quota set --instances 100 $test_project
# Update the quota for the number of CPU
openstack quota set --cores 100 $test_project

# Create an specific security group with custom rules
openstack security group create my_security_group --project $test_project
sec_group=$(openstack security group list|grep my_security_group|cut -d " " -f 2)
openstack security group rule create --protocol icmp --remote-ip 0.0.0.0/0 $sec_group
openstack security group rule create --protocol tcp --remote-ip 0.0.0.0/0 --dst-port 22 $sec_group
```

And this is done by the osm-test/scripts/upload_base_images.sh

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

curl -L -o $HOME/images/cirros-0.4.0-x86_64-disk.img http://download.cirros-cloud.net/0.4.0/cirros-0.4.0-x86_64-disk.img
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/images/cirros-0.4.0-x86_64-disk.img cirros_with_pw
# Alternative name used for the alarms robot testing
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/images/cirros-0.4.0-x86_64-disk.img cirros-0.3.5-x86_64-disk.img

```

## Verify the setup

Spin a server connected to the “external” network.

```
network_id=$(openstack network list|grep external|cut -d " " -f 2)
openstack server create --security-group my_security_group --image cirros_with_pw --nic net-id=$network_id --flavor m1.tiny test-server
```

## Check that the server is accessible.

```
server_ip_addr=$(openstack server list|grep test-server|tr " " "\n"|grep "192.168")
ssh cirros@$server_ip_addr
```

To cleanup, delete the server using openstack commands


