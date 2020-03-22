## Get the environment file for admin in Openstack

Access the Openstack dashboard in `http://n3` from the host machine

Download the .rc file for "admin" and save it in the home directory in n2 as `admin-devstack.rc`, but comment the line 

`# OS_REGION_NAME=`

## Install the Openstack client

sudo apt-get install python-openstackclient

Check the installation. In n2

`source openstack-admin.rc`
`openstack network list`

## Enable DHCP in the external network

```
network_id=$(openstack network list|grep external|cut -d " " -f 2)
# But this is easier
# if subnetwork_id has two items, select the one for IPv4 only
subnetwork_id=$(openstack network show -f value -c subnets $network_id)
openstack subnet set --dhcp $subnetwork_id
```

## Setup the test user

Still as the admin user

```
openstack project create --description a-test-project test-project
openstack user create --project test-project --password test test-user
openstack role add --project test-project --user test-user admin
```
Access the Openstack dashboard in `http://n3` from the host machine, now using the test user credentials `test-user:test`

Download the .rc file for "test-user" and save it in the home directory in n2 as `test-devstack.rc`, but comment the line 

`# OS_REGION_NAME=`

Create a file called test-osm.rc in the $HOME directory, with the following contents

```
export OSM_USER=test-user
export OSM_PASSWORD=test
export OSM_PROJECT=test-project
```

This is done by the `osm-test/scripts/devstack-setup-test.sh`

```
# Update the quota for the number of instances
openstack quota set --instances 100 $(openstack project show -f value -c id test-project)
# Update the quota for the number of CPU
openstack quota set --cores 100 $(openstack project show -f value -c id test-project)

# Create an specific security group with custom rules
openstack security group create my_security_group
sec_group=$(openstack security group list|grep my_security_group|cut -d " " -f 2)
openstack security group rule create --protocol icmp --remote-ip 0.0.0.0/0 $sec_group
openstack security group rule create --protocol tcp --remote-ip 0.0.0.0/0 --dst-port 22 $sec_group
```

And this is done by the osm-test/scripts/upload_images.sh

```
curl -L -o $HOME/bionic-server-cloudimg-amd64.img http://cloud-images.ubuntu.com/bionic/current/bionic-server-cloudimg-amd64.img
curl -L -o $HOME/cirros-0.4.0-x86_64-disk.img http://download.cirros-cloud.net/0.4.0/cirros-0.4.0-x86_64-disk.img


openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/bionic-server-cloudimg-amd64.img bionic-cloud
openstack image create --shared --disk-format qcow2 --container-format bare --file $HOME/cirros-0.4.0-x86_64-disk.img cirros_with_pw
```

## Verify the setup

Spin a server connected to the “external” network.

```
network_id=$(openstack network list|grep external|cut -d " " -f 2)
openstack server create --security-group my_security_group --image cirros_with_pw --nic net-id=$network_id --flavor m1.tiny test-server
```

## Check that the server is accessible.

```
server_ip_addr=$(openstack server list|grep test-server|cut -d " " -f 8|cut -d "=" -f 2)
ssh cirros@$server_ip_addr
```

Delete the server

## Configure the vim target in OSM

```
osm vim-create --name devstack-vim --user test-user --password test --auth_url http://192.168.122.203/identity/v3 --tenant test-project --account_type openstack --config='{security_groups: my_security_group, management_network_name: external}'
```
