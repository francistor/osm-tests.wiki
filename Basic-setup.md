## Requirements

A laptop with Ubuntu 18.04 TLS and 16GB or RAM.
KVM virtualization

## Description of the setup

The setup consists of two virtual machines, connected through the virsh default network (192.168.122.0/24).

* The OSM host, hostname "n2" and fixed IP address 192.168.122.202
* The Devstack host, hostname "n3" and fixed IP address 192.168.122.203

## Host machine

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

Insert the following lines in /etc/hosts. The same will be done later in the created virtual machines.

`192.168.122.201 n1`

`192.168.122.202 n2`

`192.168.122.202 n3`

### Generate a keypair

`ssh-keygen`

### Install the utility to create virtual machines

`sudo apt -y install libguestfs`

Make the current user member of kvm

`sudo adduser $(whoami) kvm`

## Create the OSM virtual machine (n2)

`sudo virt-builder ubuntu-18.04 -o n2.qcow2 \`
`--format qcow2 \`
`--hostname n2 \`
`--root-password password:root \`
`--edit '/etc/default/keyboard: s/^XKBLAYOUT=.*/XKBLAYOUT="es"/' \`
`--run-command "systemctl disable systemd-resolved" \`
`--run-command "systemctl stop systemd-resolved" \`
`--run-command "rm /etc/resolv.conf" \`
`--upload $HOME/osm-tests/img_gen/resolv.conf:/tmp/resolv.conf \`
`--upload $HOME/osm-tests/img_gen/hosts.txt:/tmp/hosts \`
`--upload $HOME/osm-tests/img_gen/01-netcfg.yaml.n2:/tmp/01-netcfg.yaml \`
`--run-command "mv /tmp/resolv.conf /etc/resolv.conf" \`
`--run-command "mv /tmp/hosts /etc/hosts" \`
`--run-command "mv /tmp/01-netcfg.yaml /etc/netplan/01-netcfg.yaml" \`
`--run-command "sudo useradd -s /bin/bash -d /opt/stack -m stack" \`
`--run-command 'echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack' \`
`--run-command "sudo useradd -s /bin/bash -p osm -m osm" \`
`--run-command "echo osm | passwd osm –stdin" \`
`--run-command 'echo "osm ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/osm'`

