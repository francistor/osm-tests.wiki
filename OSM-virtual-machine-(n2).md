## OSM virtual machine (n2)

```
sudo virt-builder ubuntu-18.04 -o n2.qcow2 \
--format qcow2 \
--hostname n2 \
--size 20G \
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
--run-command "apt-get -y update && apt install -y git"
```
Launch the virtual machine

```
virt-install \
--noautoconsole \
--connect=qemu:///system \
--import \
--name=n2-new \
--ram=5000 \
--vcpus=2 \
--arch=x86_64 \
--os-type=linux \
--os-variant=ubuntu18.04 \
--virt-type kvm \
--disk path=n2.qcow2,format=qcow2,bus=virtio \
--network network=default,model=virtio \
--graphics vnc,keymap=local
```
Do the initial setup

```
# For some reason this does not work above
ssh root@n2 'rm /etc/resolv.conf && echo nameserver 8.8.8.8 > /etc/resolv.conf'
ssh root@n3 'passwd osm'
ssh-copy-id osm@n2
```

Install osm in n2

```
wget https://osm-download.etsi.org/ftp/osm-7.0-seven/install_osm.sh
chmod +x install_osm.sh
./install_osm.sh -c k8s 2>&1 | tee osm_install_log.txt

# Install monitoring
git clone "https://osm.etsi.org/gerrit/osm/devops
cd ~/devops/
git pull "https://osm.etsi.org/gerrit/osm/devops" refs/changes/72/8372/10
cd ~/devops/installers/
./full_install_osm.sh -o k8s_monitor -D $HOME/devops

# Disable swap permanently by editing the /etc/fstab file, and adding a comment before the line that refers the swap

# /swap.img	none	swap	sw	0	0

```