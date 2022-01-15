Sometimes it is necessary to hack a container modifying the python code.

If restarting the process also restarts the container, as it is the case for single process OSM components, it is necessary to modify the deployment or statefulset, changing the command executed to be inside an infinite loop.

For instance, for RO, the deployment may be changed using

`kubectl -n osm edit deployment ro`

```
spec:
  template:
    spec:
      containers:
      - args: [ "while true; do sleep 30; done;" ]
        command: ["/bin/bash", "-c", "--"]
```