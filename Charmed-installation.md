
# Charmed OSM Release 9

## Tweaking the configuration

Set OSM_HOSTNAME to `nbi.192.168.122.202.nip.io:443`

In order for the robot tests to execute properly, set in envfile.rc (`tests/robot-systest` directory)

```
export PROMETHEUS_HOSTNAME=prometheus.192.168.122.202.nip.io
export PROMETHEUS_PORT=80
```

Notice that those variables are referenced in resources/common_helpers.py

## Configuring the image

If Juju reports errors "Not found" when retrieving an image, use this

```
# Download the image forcing the creation of a container
# From one of the nodes of the LXD container
sudo lxc launch ubuntu:bionic test
sudo lxc stop test
sudo lxc delete test
sudo lxc image list
# Get the <fingerprint> from the previous command 
sudo lxc image alias create juju/bionic/amd64 <fingerprint>
```

## Getting the kubeconfig file for microk8s

```
microk8s config
```



# Deprecated

## Installation caveats

The current user is added to the microk8s group, but it does not take effect in the current session, and the process fails.

It is necessary to create the microk8s group and add the current user to it beforehand.

Juju does not install. It is necessary to do it beforehand.

```
sudo groupadd microk8s
sudo usermod -a -G microk8s `whoami`

```

The installation requires at least 150GB of disk space.

The step `Creating k8s resources for controller "controller-osm-vca"` fails with timeout unless a lot of resources (9GB of memory, 5CPU) are assigned to the virtual machine.

There are other failures, such as "juju not found" that prevent the installation from complete smoothly. Retrying again without cleaning seems to end up in success normally.

The 8.0.4 installer does not work. Use the one in master branch instead.

## Using external kubernetes cluster

The K8S cluster needs metallb, a default storage class and an ingress controller

`sudo git clone http://osm.etsi.org/gerrit/osm/devops.git /usr/share/osm-devops`

`/usr/share/osm-devops/installers/charmed_install.sh --k8s $HOME/.kube/config`

## Need to add in RO statefulset

```
        - name: RO_DB_HOST
          value: mariadb-k8s
        - name: RO_DB_USER
          value: mano
        - name: RO_DB_PASSWORD
          value: manopw
        - name: RO_DB_ROOT_PASSWORD
          value: osm4u

```

## Version 9

yq installed by default is version 4 which has an incompatible syntax.

Modify the installer to use

```
sudo snap install juju --classic --channel=2.8/stable
```

Juju does not install well. Do it beforehand

```
sudo snap install juju --classic --channel=2.8/stable
```
