## Concepts

A `resource` is for instance a virtual machine, on which `measures` are collected and aggregated according to `metrics`. Metrics most importantly use an aggregation policy that defines a granularity and a set of aggregation methods (mean, max, min...). 

Get the id of a virtual machine with `openstack server list`. Then `gnocchi resource show <id>` will print details about the resource and the metrics stored, each one with its corresponding id. Using gnocchi `mesasures show <metric-id>` will print the values.

## Install Gnocchi client

`pip install gnocchiclient`

Set the path in .bashrc

`PATH="$HOME/.local/bin:$PATH"`

To execute, source an Openstack .rc file and use `gnocchi`


Not all archive policies support rate:mean
```
gnocchi archive-policy list

+----------------------+-------------+-----------------------------------------------------------------------+---------------------------------+
| name                 | back_window | definition                                                            | aggregation_methods             |
+----------------------+-------------+-----------------------------------------------------------------------+---------------------------------+
| bool                 |        3600 | - timespan: 365 days, 0:00:00, granularity: 0:00:01, points: 31536000 | last                            |
| ceilometer-high      |           0 | - timespan: 1:00:00, granularity: 0:00:01, points: 3600               | mean                            |
|                      |             | - timespan: 1 day, 0:00:00, granularity: 0:01:00, points: 1440        |                                 |
|                      |             | - timespan: 365 days, 0:00:00, granularity: 1:00:00, points: 8760     |                                 |
| ceilometer-high-rate |           0 | - timespan: 1:00:00, granularity: 0:00:01, points: 3600               | mean, rate:mean                 |
|                      |             | - timespan: 1 day, 0:00:00, granularity: 0:01:00, points: 1440        |                                 |
|                      |             | - timespan: 365 days, 0:00:00, granularity: 1:00:00, points: 8760     |                                 |
| ceilometer-low       |           0 | - timespan: 30 days, 0:00:00, granularity: 0:05:00, points: 8640      | mean                            |
| ceilometer-low-rate  |           0 | - timespan: 30 days, 0:00:00, granularity: 0:05:00, points: 8640      | mean, rate:mean                 |
| high                 |           0 | - timespan: 1:00:00, granularity: 0:00:01, points: 3600               | sum, max, count, mean, min, std |
|                      |             | - timespan: 7 days, 0:00:00, granularity: 0:01:00, points: 10080      |                                 |
|                      |             | - timespan: 365 days, 0:00:00, granularity: 1:00:00, points: 8760     |                                 |
| low                  |           0 | - timespan: 30 days, 0:00:00, granularity: 0:05:00, points: 8640      | sum, max, count, mean, min, std |
| medium               |           0 | - timespan: 7 days, 0:00:00, granularity: 0:01:00, points: 10080      | sum, max, count, mean, min, std |
|                      |             | - timespan: 365 days, 0:00:00, granularity: 1:00:00, points: 8760     |                                 |
+----------------------+-------------+-----------------------------------------------------------------------+---------------------------------+

```


