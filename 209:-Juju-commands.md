## Juju commands

There should be a controller named osm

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

