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

