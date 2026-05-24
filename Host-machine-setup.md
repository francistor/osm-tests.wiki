## Description of the setup

The physical network to which the host is connected (e.g. the home WLAN) is supposed to be 192.168.0.0/24. 

Two virsh networks are used.
* The first one, virsh "default", (192.168.122.0/24). 
* Another network (192.168.130.0/24, virsh "provider-net") is used for connectivity to the virtual machines created in the Openstack.

OSM and Openstack will be hosted in two virtual machines.
* The OSM host, hostname "n2" and fixed IP address 192.168.122.202. Not connected to the `provider-net` network
* The Devstack host, hostname "n3" and fixed IP address 192.168.122.203 and 192.168.130.203

## Host machine

This guide assumes the host is an Ubuntu 20.04 desktop with at least 16GB of RAM.

## Disable Network Manager

```
sudo systemctl stop NetworkManager.service
sudo systemctl disable NetworkManager.service

sudo systemctl stop NetworkManager-wait-online.service
sudo systemctl disable NetworkManager-wait-online.service

sudo systemctl stop NetworkManager-dispatcher.service
sudo systemctl disable NetworkManager-dispatcher.service

sudo systemctl stop network-manager.service
sudo systemctl disable network-manager.service
```

And restart

### Virtualization

Install KVM virtualization (if not ready yet)

`sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager`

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

Two virsh networks are used. Both have forward mode "open" in order to avoid internal NAT, which will be done in the host in order to provide internet access, and DHCP disabled

* default. With address range 192.168.122.0/24. 
* provider-net. With address range 192.168.130.0/24.

```
virsh net-dumpxml default

<network connections='2'>
  <name>default</name>
  <uuid>09266408-1fbb-4528-a540-6e92fc8b455c</uuid>
  <forward mode='open'/>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:c1:05:21'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
  </ip>
</network>


virsh net-dumpxml provider-net
<network connections='2'>
  <name>provider-net</name>
  <uuid>2e374396-13ab-464e-8ef7-02cc7981b947</uuid>
  <forward mode='open'/>
  <bridge name='virbr9' stp='on' delay='0'/>
  <mac address='52:54:01:f1:05:21'/>
  <ip address='192.168.130.1' netmask='255.255.255.0'>
  </ip>
</network>

```
To create the network as persistent from the xml, use `net-define <xml file>'. Use also 'net-autostart <network-name>' to start after booting the computer.

To make changes in the network definitions use `net-edit <network-name>`. Then, to restart `net-destroy <network-name>` and `net-start <network-name>`.  

Check that it has been created with the correct attributes using `virsh net-list`

I have to restart the computer for this to take effect. TODO: Find a less intrusive way. Restarting virsh service should be enough.

In order to provide Internet access, add this IP tables rule in the host

```
sudo iptables -t nat -A POSTROUTING -s 192.168.130.0/24 ! -d 192.168.0.0/16 -j MASQUERADE
sudo iptables -t nat -A POSTROUTING -s 192.168.122.0/24 ! -d 192.168.0.0/16 -j MASQUERADE
```

If it is necessary to make any changes, list the existing rules and delete them with 
```
# List rules
sudo iptables -n -t nat -L --line-numbers

# Delete one
sudo iptables -t nat -D <chain-name> <line-number>

```

To make the change persistent 

```
# Install iptables
sudo apt install  iptables-persistent -y

# Save the rules
sudo netfilter-persistent save
sudo netfilter-persistent reload
```

Docker may install interfering rules. In order to delete all rules and start from scratch if necessary, follow the instructions in `https://gist.github.com/jstrosch/3190568`

### Edit the /etc/hosts file

Insert the following lines in /etc/hosts. The same will be done later in the created virtual machines.

`192.168.122.201 n1`

`192.168.122.202 n2`

`192.168.122.202 n3`

### Install the osm client

```
# Ubuntu 18.04 pre-requirements
sudo apt-get install python3-pip libcurl4-openssl-dev libssl-dev pycurl jinja2 python-magic verboselogs

# Install OSM Information model
sudo -H python3 -m pip install git+https://osm.etsi.org/gerrit/osm/IM --upgrade

# Install OSM client from the git repo.
sudo -H python3 -m pip install git+https://osm.etsi.org/gerrit/osm/osmclient
```


Install the openstack client and the Heat client
```
sudo apt-get install python-openstackclient

# Heat client
sudo -H pip install python-heatclient

# To avoid cryptography warnings
pip3 install cryptography==3.3.2
```

## Install Juju

Needed for some housekeeping scripts, among other uses.

```
sudo snap install juju --classic
```