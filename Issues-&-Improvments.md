## OSM unaware of VM statuses

If VM are down in Openstack, osm ns-list shows READY status.

```
francisco@n2:~$ osm ns-list
+---------------------+--------------------------------------+---------------------+----------+-------------------+---------------+
| ns instance name    | id                                   | date                | ns state | current operation | error details |
+---------------------+--------------------------------------+---------------------+----------+-------------------+---------------+
| ubuntu_2vdu_day2_ns | 7025773e-7c05-42e8-adff-d747d2976341 | 2020-03-22T20:29:16 | READY    | IDLE (None)       | N/A           |
+---------------------+--------------------------------------+---------------------+----------+-------------------+---------------+
```

```
francisco@n2:~$ openstack server list
+--------------------------------------+--------------------------------+---------+------------------------------------------------------------------------------------------+----------------+--------------+
| ID                                   | Name                           | Status  | Networks                                                                                 | Image          | Flavor       |
+--------------------------------------+--------------------------------+---------+------------------------------------------------------------------------------------------+----------------+--------------+
| 58c93d06-8248-4d16-bf36-45c82ea73061 | ubuntu_2vdu_day2_ns-2-dataVM-1 | SHUTOFF | ubuntu_2vdu_day2_ns-internal=192.168.231.171; ubuntu_2vdu_day2_ns-datanet=192.168.16.58  | cirros_with_pw | dataVM-flv-2 |
| dbf4ca01-88d0-4f85-ae27-582836ad0daf | ubuntu_2vdu_day2_ns-2-mgmtVM-1 | SHUTOFF | ubuntu_2vdu_day2_ns-internal=192.168.231.104; external=2001:db8::33f, 192.168.122.239    | bionic-cloud   | dataVM-flv-1 |
| c2490311-7caf-4737-bc06-960932295576 | ubuntu_2vdu_day2_ns-1-dataVM-1 | SHUTOFF | ubuntu_2vdu_day2_ns-internal=192.168.242.182; ubuntu_2vdu_day2_ns-datanet=192.168.16.173 | cirros_with_pw | dataVM-flv-2 |
| 19170576-32cf-4e33-a8f2-0a149dd22c25 | ubuntu_2vdu_day2_ns-1-mgmtVM-1 | SHUTOFF | ubuntu_2vdu_day2_ns-internal=192.168.242.159; external=2001:db8::147, 192.168.122.219    | bionic-cloud   | dataVM-flv-1 |
+--------------------------------------+--------------------------------+---------+------------------------------------------------------------------------------------------+----------------+--------------+
```
## Deployments fail if RO started when VIM not available

Shows as an error in OSM stating that cannot get the id for the specified tenant name.

## Base Execution Environment tries to install software every time the pod starts

## Mon

To get the metrics requested not answered by Gnocchi

```
sudo tcpdump -i any host n3 -v|grep "does not"
```

* When requesting cpu_utilization, the exception thrown if the aggregation does not exist is not catched for the fallback. CPU metric is thus not retrieved


