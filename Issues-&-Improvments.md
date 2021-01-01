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

### Ussuri

```
01/01/2021 01:23:14 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Using gnocchi backend to collect metric
01/01/2021 01:23:14 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INSTANCE and metric_name: cpu_utilization and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 

N2VC 2021-01-01 13:23:15.012935 (+0.000)   n2vc_juju_conn.py::N2VCJujuConnector.__init__():148
api_proxy is not configured
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.juju - INFO - N2VC juju connector initialized
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - ERROR - Error collecting metric cpu_utilization for vdu sa_01-vnf_with_v-1-hackfest_basic_metrics-VM-0
Traceback (most recent call last):
  File "/usr/lib/python3/dist-packages/osm_mon/collector/vnf_collectors/openstack.py", line 130, in collect
    value = self.backend.collect_metric(metric_type, openstack_metric_name, resource_id)
  File "/usr/lib/python3/dist-packages/osm_mon/collector/vnf_collectors/openstack.py", line 185, in collect_metric
    return self._collect_instance_metric(metric_name, resource_id)
  File "/usr/lib/python3/dist-packages/osm_mon/collector/vnf_collectors/openstack.py", line 218, in _collect_instance_metric
    resource_id=resource_id)
  File "/usr/lib/python3/dist-packages/gnocchiclient/v1/metric.py", line 279, in get_measures
    measures = self._get(url, params=params).json()
  File "/usr/lib/python3/dist-packages/gnocchiclient/v1/base.py", line 37, in _get
    return self.client.api.get(*args, **kwargs)
  File "/usr/local/lib/python3.6/dist-packages/keystoneauth1/adapter.py", line 395, in get
    return self.request(url, 'GET', **kwargs)
  File "/usr/lib/python3/dist-packages/gnocchiclient/client.py", line 52, in request
    raise exceptions.from_response(resp, method)
  File "/usr/lib/python3/dist-packages/gnocchiclient/exceptions.py", line 245, in from_response
    if enhanced_cls.match.match(desc):
TypeError: expected string or bytes-like object
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Error in metric collection: expected string or bytes-like object
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INSTANCE and metric_name: average_memory_utilization and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - value: 179.734375
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INTERFACE_ALL and metric_name: packets_sent and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - metric value is empty
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INTERFACE_ALL and metric_name: packets_received and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - metric value is empty
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INSTANCE and metric_name: disk_read_ops and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - metric value is empty
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INSTANCE and metric_name: disk_write_ops and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - metric value is empty
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INSTANCE and metric_name: disk_read_bytes and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - metric value is empty
01/01/2021 01:23:15 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INSTANCE and metric_name: disk_write_bytes and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:16 PM - osm_mon.collector.vnf_collectors.openstack - INFO - metric value is empty
01/01/2021 01:23:16 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INTERFACE_ALL and metric_name: packets_out_dropped and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:16 PM - osm_mon.collector.vnf_collectors.openstack - INFO - value: 0.0
01/01/2021 01:23:16 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INTERFACE_ALL and metric_name: packets_in_dropped and resource_id 41d7f864-5093-4da2-866f-9831dd4aea61 and 
01/01/2021 01:23:16 PM - osm_mon.collector.vnf_collectors.openstack - INFO - value: 0.0
01/01/2021 01:23:18 PM - osm_mon.evaluator.backends.prometheus - INFO - Querying Prometheus: http://prometheus:9090/api/v1/query?query=osm_cpu_utilization{ns_id="aca18252-579c-482f-822d-5a6d8114f93f",vnf_member_index="1",vdu_name="sa_01-vnf_with_v-1-hackfest_basic_metrics-VM-0"}
01/01/2021 01:23:18 PM - osm_mon.evaluator.service - WARNING - No metric result for alarm 05b03682-aa74-49f1-8576-9f57927d5bcc
01/01/2021 01:23:18 PM - osm_mon.evaluator.evaluator - INFO - Sent alarm notification: {'schema_version': '1.1', 'schema_type': 'notify_alarm', 'notify_details': {'alarm_uuid': '05b03682-aa74-49f1-8576-9f57927d5bcc', 'metric_name': 'cpu_utilization', 'threshold_value': 60.0, 'operation': 'gt', 'severity': 'critical', 'status': 'insufficient-data', 'start_date': '01-01-2021 13:23:18', 'tags': {'ns_id': 'aca18252-579c-482f-822d-5a6d8114f93f', 'vnf_member_index': '1', 'vdu_name': 'sa_01-vnf_with_v-1-hackfest_basic_metrics-VM-0'}}}

```

A network trace shows non existing metrics

```
	{"code": 404, "title": "Not Found", "description": {"cause": "Aggregation method does not exist for this metric", "detail": {"metric": "71c5b404-8ddc-4fd7-a473-f703cdd83038", "aggregation_method": "rate:mean"}}}[!http]
	{"code": 404, "title": "Not Found", "description": "Metric network.outgoing.packets.rate does not exist"}[!http]
	{"code": 404, "title": "Not Found", "description": "Metric network.incoming.packets.rate does not exist"}[!http]
	{"code": 404, "title": "Not Found", "description": "Metric disk.read.requests.rate does not exist"}[!http]
	{"code": 404, "title": "Not Found", "description": "Metric disk.write.requests.rate does not exist"}[!http]
	{"code": 404, "title": "Not Found", "description": "Metric disk.read.bytes.rate does not exist"}[!http]
	{"code": 404, "title": "Not Found", "description": "Metric disk.write.bytes.rate does not exist"}[!http]
```

### Queens

This is a snapshot of the metrics that are successfully collected

```
# HELP osm_average_memory_utilization OSM metric
# TYPE osm_average_memory_utilization gauge
osm_average_memory_utilization{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 203.0
# HELP osm_packets_sent OSM metric
# TYPE osm_packets_sent gauge
osm_packets_sent{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 0.5134313611
# HELP osm_packets_received OSM metric
# TYPE osm_packets_received gauge
osm_packets_received{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 0.0333477695
# HELP osm_disk_read_ops OSM metric
# TYPE osm_disk_read_ops gauge
osm_disk_read_ops{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 0.2734391771
# HELP osm_disk_write_ops OSM metric
# TYPE osm_disk_write_ops gauge
osm_disk_write_ops{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 0.5233152162
# HELP osm_disk_read_bytes OSM metric
# TYPE osm_disk_read_bytes gauge
osm_disk_read_bytes{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 8985.4266065295
# HELP osm_disk_write_bytes OSM metric
# TYPE osm_disk_write_bytes gauge
osm_disk_write_bytes{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 12630.4325177739
# HELP osm_packets_out_dropped OSM metric
# TYPE osm_packets_out_dropped gauge
osm_packets_out_dropped{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 0.0
# HELP osm_packets_in_dropped OSM metric
# TYPE osm_packets_in_dropped gauge
osm_packets_in_dropped{ns_id="4de81a01-8444-4bc1-948b-da3a48f576fc",ns_name="hackfest_basic-ns-metrics",project_id="2a734389-382a-411b-b991-87a307ba50d4",vdu_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vnf_member_index="1"} 0.0
# HELP osm_vm_status OSM metric
# TYPE osm_vm_status gauge
osm_vm_status{ns_name="hackfest_basic-ns-metrics",nsr_id="4de81a01-8444-4bc1-948b-da3a48f576fc",project_id="2a734389-382a-411b-b991-87a307ba50d4",resource_uuid="b1b7e2fb-d263-4545-a9d3-321ef26e3667",vdur_name="hackfest_basic-n-1-hackfest_basic_metrics-VM-0",vim_account_id="99b7c631-e7d3-44b1-8bed-8e19f77af862",vnf_member_index="1"} 1.0
```

For CPU, the following error occurs

```
12/28/2020 02:22:57 PM - osm_mon.collector.vnf_collectors.openstack - ERROR - Error collecting metric cpu_utilization for vdu hackfest_basic-n-1-hackfest_basic_metrics-VM-0
Traceback (most recent call last):
  File "/usr/lib/python3/dist-packages/osm_mon/collector/vnf_collectors/openstack.py", line 130, in collect
    value = self.backend.collect_metric(metric_type, openstack_metric_name, resource_id)
  File "/usr/lib/python3/dist-packages/osm_mon/collector/vnf_collectors/openstack.py", line 185, in collect_metric
    return self._collect_instance_metric(metric_name, resource_id)
  File "/usr/lib/python3/dist-packages/osm_mon/collector/vnf_collectors/openstack.py", line 218, in _collect_instance_metric
    resource_id=resource_id)
  File "/usr/lib/python3/dist-packages/gnocchiclient/v1/metric.py", line 279, in get_measures
    measures = self._get(url, params=params).json()
  File "/usr/lib/python3/dist-packages/gnocchiclient/v1/base.py", line 37, in _get
    return self.client.api.get(*args, **kwargs)
  File "/usr/local/lib/python3.6/dist-packages/keystoneauth1/adapter.py", line 395, in get
    return self.request(url, 'GET', **kwargs)
  File "/usr/lib/python3/dist-packages/gnocchiclient/client.py", line 52, in request
    raise exceptions.from_response(resp, method)
  File "/usr/lib/python3/dist-packages/gnocchiclient/exceptions.py", line 245, in from_response
    if enhanced_cls.match.match(desc):
TypeError: expected string or bytes-like object
12/28/2020 02:22:57 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Error in metric collection: expected string or bytes-like object
12/28/2020 02:22:57 PM - osm_mon.collector.vnf_collectors.openstack - INFO - Collecting metric type: MetricType.INSTANCE and metric_name: average_memory_utilization and resource_id b1b7e2fb-d263-4545-a9d3-321ef26e3667 and 
```
## Test errors

### Basic 12. NS primitives

Need to update image name to unbunto16.04 (with dot)

Install hook fails with

```
all subprocess.CalledProcessError: Command '['pip3', 'install', '-U', '--no-index', '-f', 'wheelhouse', 'setuptools-scm']' returned non-zero exit status 1
```

## Issue with helm 2.5

To avoid K8s cluster initialization failure, uninstall helm 2.5 and install helm 2.7 in LCM pod

```
rm /usr/local/bin/helm
curl https://get.helm.sh/helm-v2.17.0-linux-amd64.tar.gz --output helm-v2.17.0.tar.gz && tar -zxvf helm-v2.17.0.tar.gz && mv linux-amd64/helm /usr/local/bin/helm && rm -r linux-amd64/
```



