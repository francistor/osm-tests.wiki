Create the virtual machine

```
sudo virt-builder ubuntu-18.04 -o n3.qcow2 \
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
--run-command "apt-get -y update && apt install -y git" 
```
Launch the virtual machine

```
virt-install \
--noautoconsole \
--connect=qemu:///system \
--import \
--name=n3-new \
--ram=5000 \
--vcpus=2 \
--arch=x86_64 \
--os-type=linux \
--os-variant=ubuntu18.04 \
--virt-type kvm \
--disk path=n3.qcow2,format=qcow2,bus=virtio \
--network network=default,model=virtio \
--graphics vnc,keymap=local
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
ssh stack@n3 git clone https://opendev.org/openstack/devstack
scp $HOME/osm-tests/img_gen/local.conf stack@n3:./devstack
```

Configure a bridge (br-out) for external network, on which `ens3` and the Openstack bridge `br-ex` will be connected. Otherwise the default Devstack setup will create an isolated network.

```
scp $HOME/img_gen/01-netcfg.yaml.postinstall.n3 root@n3:/etc/netplan/01-netcfg.yaml
ssh root@n3 'netplan generate && netplan apply'
```

Install devstack in n3 **using the console**, otherwise the connection will be lost. Usually it is necesary to reboot first. Login using "stack" user.
```
cd devstack
./stack.sh
```
### Post Devstack installation fixed

The devstack installation script associates the gateway address `(192.168.122.1)` to `br-ex`. Remove it if necessary using

```
sudo ip addr delete 192.168.122.1 dev br-ex
```

The working configuration must be tuned in such a way that

* br-ex owns the IP address of the Virtual Machine (192.168.122.203)
* br-ex has br-out as a port
* there is a route to 192.168.122.0/24 using br-ex

Adding this in `/etc/rc.local` with execute permissions will do the tricks (For some reason, trying to fix the netplan configuration not having the IP address associated to br-out does not work).

```
#!/bin/bash
ip addr delete 192.168.122.203/24 dev br-out
ip addr add 192.168.122.203/24 dev br-ex
ip link set br-ex up
```

After the installation is finished, edit the “public” network to:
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