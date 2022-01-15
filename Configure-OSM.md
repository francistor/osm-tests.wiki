## Install yq

This is necessary for some test scripts

`sudo snap install yq`

## Create a test user and project in OSM

```
osm --hostname n2 project-create test-project
osm --hostname n2 user-create --password test --projects test-project test-user
```

Set environment variables to work with the newly created user. Or the user, password and project need to be specified in each command invokation.

```
export OSM_HOSTNAME=n2
export OSM_PORT=9999
export OSM_USER=test-user
export OSM_PASSWORD=test
export OSM_PROJECT=test-project
```

Create a file with the above contents, named test-osm.rc and save it in the $HOME location.

## Configure the vim target in OSM

Note: Due to a bug in osm client, the environment variables need to be set to create the vim. Otherwise the vim is associated to the admin project.

Note: It seems vims are not deleted correctly.

```
source test-osm.rc
osm vim-create --name devstack-vim --user test-user --password test --auth_url http://192.168.122.203/identity/v3 --tenant test-project --account_type openstack --config='{security_groups: my_security_group, management_network_name: external}'
```
If a microstack is used

```
osm vim-create --name microstack-vim --user test-user --password test --auth_url http://10.20.20.1:5000/v3 --tenant test-project --account_type openstack --config='{security_groups: my_security_group, management_network_name: external}'
```

Add a k8s cluster. The following snippet assumes that the kube config file has been stored in kube-osm.config

```
osm k8scluster-add --creds /home/francisco/kube-osm.config --version v1 --vim devstack-vim --k8s-nets '{"net1": "external", "net2": "mgmtnet"}' k8s-test --description "K8S cluster"
```

## Keypair used in the descriptors

The scripts will use --ssh_keys pointing to `$HOME/.ssh/id_rsa.pub`. Make sure that this file exists

## For Juju optimization

The script in `osm-tests/scripts/housekeeping/juju.cache.sh` should pre-load some base images to speed-up charm creation.
