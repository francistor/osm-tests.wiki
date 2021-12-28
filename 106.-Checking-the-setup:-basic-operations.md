## Quick
Once performed the installation of the host, and osm and devstack machines, check that everything works.

The following script sequence will install all packages defined in `osm-tests/scripts/housekeeping/package_list.sh`, check that are running ok, and then delete them.

```
$HOME/osm-tests/scripts/housekeeping/create_all_packages.sh
$HOME/osm-tests/scripts/tests/create_destroy_all_ns.sh
```

## Manual

Source `test-osm.rc`

Choose one package and onboard the VNF and NS descriptor. For instance, for hackfest_basic_metrics_cirros

```
osm vnfpkg-create osm-packages/hackfest_basic_metrics_cirros_vnf
osm nspkg-create osm-packages/hackfest_basic_metrics_cirros_ns
```

Deploy the NS using the following command. Notice the usage of a previously generated keypair. Also the VIM account has to be created beforehand. The name of the management network in the descriptor (mgmtnet) is mapped to the real name of the 

```
osm ns-create --wait --nsd_name hackfest_basic_metrics_cirros-ns --ns_name myNetworkService --ssh_keys $HOME/.ssh/id_rsa.pub --vim_account devstack-vim --config "{vld: [ {name: mgmtnet, vim-network-name: external} ] }"
```

The create_ns.sh <ns-package-name> utility will basically execute the command above.

Redirect the UI port (80) to locahost:8888

```
kubectl --namespace osm port-forward svc/ng-ui 8888:80
```

And access the gui using `http://localhost:8888`, and login using test-user:test

To log to the machine, get the IP address and use ssh with the injected key for the default user (`ubuntu`) in Ubuntu servers)

`ssh -i .ssh/id_rsa ubuntu@<ip-address>`





