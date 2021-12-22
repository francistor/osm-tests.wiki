Clone the osm-tests repository

`git clone https://github.com/francistor/osm-tests.git`


Create the virtual machine

```
sudo virt-builder ubuntu-20.04 -o images/n2.qcow2 \
--format qcow2 \
--hostname n2 \
--size 40G \
--root-password password:root \
--edit '/etc/default/keyboard: s/^XKBLAYOUT=.*/XKBLAYOUT="es"/' \
--run-command "systemctl disable systemd-resolved" \
--run-command "systemctl stop systemd-resolved" \
--upload $HOME/osm-tests/img_gen/hosts.txt:/tmp/hosts \
--upload $HOME/osm-tests/img_gen/01-netcfg.yaml.n2:/tmp/01-netcfg.yaml \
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
--run-command "apt-get -y update && apt-get -y upgrade && apt install -y git" \
--run-command "apt install -y snapd" \
--run-command "apt install software-properties-common" \
--run-command "apt install -y curl"
```
Launch the virtual machine. If the host has 16GB, 5GB is the minimum for OSM, in order to avoid heavy swapping.

```
virt-install \
--noautoconsole \
--connect=qemu:///system \
--import \
--name=n2 \
--ram=5000 \
--vcpus=2 \
--arch=x86_64 \
--os-type=linux \
--os-variant=ubuntu18.04 \
--virt-type kvm \
--disk path=images/n2.qcow2,format=qcow2,bus=virtio \
--network network=default,model=virtio \
--network network=provider-net,model=virtio \
--graphics vnc,keymap=local
```

Assign an IP address in the range 192.168.130 to the second interface.

Do the initial setup

```
# For some reason this does not work above
ssh root@n2 'rm /etc/resolv.conf && echo nameserver 8.8.8.8 > /etc/resolv.conf'

# Assign password to osm user
ssh root@n2 'passwd osm'
ssh-copy-id osm@n2

# Disable swap
swapoff -a 
```

Install osm with monitoring in n2

```
wget https://osm-download.etsi.org/ftp/osm-9.0-nine/install_osm.sh
chmod +x install_osm.sh
./install_osm.sh -c k8s -n ngui --k8s_monitor 2>&1 | tee osm_install_log.txt

# Disable swap permanently by editing the /etc/fstab file, and adding a comment before the line that refers the swap

# /swap.img	none	swap	sw	0	0

```

Install the openstack client

`sudo apt-get install python-openstackclient`