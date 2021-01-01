## Issues with 8.0.4 MON version

The collection of the `cpu_util` metrics relies on the existence of a `rate:mean` aggregation, which is not always available, although it falls back to getting the raw value using the default aggregation (mean) and calculate the rate internally, using the delta between two samples.

The default archive-policy in the Devstack installation of Gnocchi is `ceilometer-low`. It can be changed to `ceilometer-high` to get the rate:mean aggregation. Or better, this can be done for some metrics only, such as `cpu`, by tweaking appropriately the `/etc/ceilometer/pipeline.yaml` file.

Besides that, most of the current OSM metrics do not work. All the ones whose name ends with `.rate` do not exist anymore, and the disk metrics are not assigned to the instance resource, but to a specific disk resource whose instance_id points to the instance.

A separate process is created for each VNF. If the total collection time is higher than 30 seconds, zombie processes start to appear.

## Changes in the code

### Dynamic aggregations

In order not to rely on a pre-existing aggregation, it is assumed that only the default (mean) exists, and the rate may be calculated dynamically by Gnocchi. The `GNOCCHI_OPERATIONS` dictionary points to the Gnocchi operation (see https://gnocchi.xyz/rest.html#dynamic-aggregates) to be executed for each metric collection, using the fetch operation. There may be two types of operations:
* Operations requesting a direct aggregation. In this case, the second parameter for each dictionary entry is the aggregation name
* Operations executing a dynamic aggregation. In this case, the second parameter for each dictionary entry is the scaling factor to apply. The name of the primary and secondary aggregations are specified already in the operation.

### Retrieval of disk metrics

`DISK_METRICS` are defined such that the resource_id is searched by looking for a `instance_disk` type

### Collection of metrics

A `ProcessPoolExecutor` is used, so that the number of launched processes is kept bounded (fixed size to at most 10). There is also another implementation using Threads, which does not seem to behave particularly better.

## Building the code

Checkout common and N2VC and install them using

```
python3 -m pip install -e <code-folder>
```

Checkout MON module and modify the setup.py to delete the two projects above from install_requires=. Then install

```
python3 -m pip install -e <code-folder>
```

The `dev-environment.sh` file contains the instructions to:
* Bring the Kubernetes ports for Kafka and Mongo
* Create the environment variables needed. Those include some secrets that can be retrieved by using `kubectl get secret mon-secret --namespace osm -o jsonpath="{.data.SECRET_ATTRIBUTE}" | base64 --decode`


