## Host machine

This guide assumes the host is an Ubuntu 18.04 desktop with at least 16GB of RAM.

### Virtualization

Install KVM virtualization (if not ready yet)

`sudo apt install qemu qemu-kvm libvirt-bin  bridge-utils  virt-manager`

Make the current user member of kvm

`sudo adduser $(whoami) kvm`

Let it apply to the current shell

`newgrp kvm`

Install the utility to create virtual machines

`sudo apt -y install libguestfs-tools`

### Name resolution
Ubuntu uses systemd-resolved, that in my case is problematic: name resolution fails randomly. It sets the DNS server name to 127.0.0.53. In order to disable it, execute the following steps.

`rm /etc/resolv.conf`

edit `/etc/resolv.conf` adding

`nameserver 8.8.8.8`

Execute

`sudo systemctl disable systemd-resolved`

`sudo systemctl stop systemd-resolved`

### Configure the virsh network

The DHCP service will be disabled in the host using

`virsh`

`net-destroy default`

`net-edit default`

remove the `<dhcp></dhcp>` tags

`net-start default`

I have to restart the computer for this to take effect. TODO: Find a less intrusive way. Restarting virsh service should be enough.

Create a second network for connecting to the virtual machines in openstack. In order to do that, edit a file where the xml definition of the default network has been saved

`virsh net-dumpxml default > provider-net.xml`

Change the GUID and set the <ip address= > to 192.168.130.0 with mask 255.255.255.0, and the name to "provider-net"

Then, create the new network

```
virsh net-define provider-net.xml
virsh net-start provider-net
virsh net-autostart provider-net
```

Check that it has been created with the correct attributes using `virsh net-list`

### Edit the /etc/hosts file

Insert the following lines in /etc/hosts. The same will be done later in the created virtual machines.

`192.168.122.201 n1`

`192.168.122.202 n2`

`192.168.122.202 n3`

## Devstack machine (n3)

Start from an Ubuntu 18.04 image with 8MB of RAM memory, 2CPU and 30GB of space in drive.

The ens3 interface will have the 192.168.122.203 IP address. The contents of the used netplan configuration file are 

```
network:
  ethernets:
    ens3:
      addresses:
      - 192.168.122.203/24
      gateway4: 192.168.122.1
      nameservers:
        addresses:
        - 8.8.8.8
  version: 2

```

Add a new virtio interface connected to the provider-net network, but do not assign any network addresses.

Execute the following commands as root

```
# Disable system-resolved
systemctl disable systemd-resolved
systemctl stop systemd-resolved
rm /etc/resolv.conf
echo nameserver 8.8.8.8 > /etc/resolv.conf

# Create stack user
useradd -s /bin/bash -d /opt/stack -m stack"
echo "stack ALL=(ALL) NOPASSWD: ALL" | tee /etc/sudoers.d/stack
apt-get -y update && apt-get -y upgrade
apt install -y git
```
Now, in the host machine

```
# Set the password of the "stack" user
ssh root@n3 passwd stack

# Configure to avoid typing password
ssh-copy-id stack@n3

# Get Devstack code
ssh stack@n3 'git clone https://opendev.org/openstack/devstack && cd devstack && git checkout stable/ussuri'
```

The devstack bridge has to be connected to the second interface in the VM created. In order to do that, we specify the PUBLIC_INTERFACE
as the second virtio interface created and assign the FLOATING_RANGE with the addressing scheme of the provider-net in virsh. The
br-ex bridge needs an address in the provider-net interface, to be assigned using PUBLIC_NETWORK_GATEWAY. We'll use 130.2 for that 
purpose.

Copy `devstack/samples/local.conf` into the `devstack` directory, and add the following lines in the `[[local|localrc]]` section

```
# Change the ADMIN_PASSWORD as required. By default it is "nomoresecret"

# This interface will be bridged to the public network
PUBLIC_INTERFACE=ens9

# The addressing of the public network to be created by devstack. Will be a bridged extension of the
# virsh network created in the host
FLOATING_RANGE=192.168.130.0/24

# Will use .2, because this address will be assigned by Devstack to the br-ex bridge
PUBLIC_NETWORK_GATEWAY=192.168.130.2

# A set of addresses normally not assigned by the modem
Q_FLOATING_ALLOCATION_POOL=start=192.168.130.210,end=192.168.130.254

# Enable ceilometer and gnocchi, pointing to the stable branch
enable_plugin ceilometer https://git.openstack.org/openstack/ceilometer.git stable/ussuri
CEILOMETER_BACKEND=gnocchi
```

Reboot the virtual machine

After rebooting `br-ex` will not have the 192.168.130.2 address

Create an /etc/rc.local file with the following contents, give it execution permissions, and execute it. Notice the shebang line.

```
#!/bin/sh -e

# Assign the IP address to br-ex
ip addr add 192.168.130.2 dev br-ex

# Interfaces up
ip link set br-ex up
ip link set ens9 up

# Add route to provider-net network
ip route add 192.168.130.0/24 dev br-ex src 192.168.130.2

# Attach the loop device for Cinder. For some reason gets lost
losetup -f /opt/stack/data/stack-volumes-lvmdriver-1-backing-file

```

As post-installation tasks, edit the “public” network using the Openstack GUI and as `admin` user, to:
* Make it “shared”
* Name it “external”, for compatibility with the descriptors
* Enable DHCP

Notice that the auth_url (identity service) is different from the one in microstack, and looks like

`http://192.168.122.203/v3` (the v3 part is not reported by Horizon)

Enable the metadata service by editing `/etc/nova/nova.conf` and making sure that “metadata” is in the enabled_apis configuration property

`enabled_apis = osapi_compute,metadata`

Enable the injection of a route to the metadata service in networks without router by editing the file `/etc/neutron/dhcp_agent.ini` and setting

`enable_isolated_metadata = True`

The openstack services must be reset to enable the changes.

## Debug the openstack

Openstack processes run as services

sudo systemctl list-units --type=service|grep devstack

To check the logs of a module

sudo journalctl -f --unit devstack@n-cpu.service --unit devstack@c-vol.service

If there are errors creating volumes

`sudo losetup -f /opt/stack/data/stack-volumes-lvmdriver-1-backing-file`

and restart cinder

