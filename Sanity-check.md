Once performed the installation of the host, and osm and devstack machines, check that everything works.

The following script sequence will install all the defined network service packages, check that are running ok, and then delete them.

```
$HOME/osm-tests/scripts/housekeeping/create_all_packages.sh
$HOME/osm-tests/scripts/tests/create_destroy_all_ns.sh
```
