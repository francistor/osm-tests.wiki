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

Create the image

```
sudo virt-builder ubuntu-18.04 -o images/n3.qcow2 \
--format qcow2 \
--hostname n3 \
--size 30G \
--root-password password:root \
--edit '/etc/default/keyboard: s/^XKBLAYOUT=.*/XKBLAYOUT="es"/' \
--run-command "systemctl disable systemd-resolved" \
--run-command "systemctl stop systemd-resolved" \
--upload $HOME/osm-tests/img_gen/hosts.txt:/tmp/hosts \
--upload $HOME/osm-tests/img_gen/01-netcfg.yaml.n3:/tmp/01-netcfg.yaml \
--run-command "mv /tmp/hosts /etc/hosts" \
--run-command "mv /tmp/01-netcfg.yaml /etc/netplan/01-netcfg.yaml" \
--run-command "useradd -s /bin/bash -d /opt/stack -m stack" \
--run-command 'echo "stack ALL=(ALL) NOPASSWD: ALL" | tee /etc/sudoers.d/stack' \
--run-command "useradd -s /bin/bash -p osm -m osm" \
--run-command 'echo "osm ALL=(ALL) NOPASSWD: ALL" | tee /etc/sudoers.d/osm' \
--run-command "ssh-keygen -A" \
--edit '/etc/ssh/sshd_config: s/#PermitRootLogin.*/PermitRootLogin yes/' \
--run-command "rm /etc/resolv.conf" \
--run-command "echo nameserver 8.8.8.8 > /etc/resolv.conf" \
--run-command "apt-get -y update && apt-get -y upgrade" \
--run-command "apt install -y git" \
```

Do the initial setup

```
# This does not work if done above
ssh root@n3 'rm /etc/resolv.conf && echo nameserver 8.8.8.8 > /etc/resolv.conf'
# Set the password of the "stack" user
ssh root@n3 passwd stack
# Configure to avoid typing password
ssh-copy-id stack@n3

# Install devstack 
ssh stack@n3 'git clone https://opendev.org/openstack/devstack && cd devstack && git checkout stable/ussuri'
scp $HOME/osm-tests/img_gen/local.2intf.conf stack@n3:./devstack/local.conf