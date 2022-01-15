## Setup

The kubernetes cluster on which OSM resides is setup as a cloud for the Juju client, and a controller is bootstrapped there, in the namespace `controller-osm`.

An LXD cluster is also installed and setup as another cloud for the controller, with the name `lxd-cloud`. This one is the default.


## Juju commands

There should be a controller named `osm`

```
juju controllers
```

To see the details of the osm controller

```
juju show-controller osm
```

To see all the models for different Network services

```
juju models
```

To see the logs of a model, first switch to it, then execute the debug-log command

```
juju switch <model-uuid>
juju debug-log
```

To destroy a model and all associated resources

```
juju destroy-model <model-id>
```

