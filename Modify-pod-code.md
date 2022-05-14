Sometimes it is necessary to hack a container modifying the python code.

If restarting the process also restarts the container, as it is the case for single process OSM components, it is necessary to modify the deployment or statefulset, changing the command executed to be inside an infinite loop.

Also, in order to be able to modify files, it is necessary to execute the pod as root

For instance, for RO, the deployment may be changed using

`kubectl -n osm edit deployment ro`

```
spec:
  template:
    spec:
      securityContext:
        runAsUser: 0
        runAsGroup: 0
      containers:
      - args: [ "while true; do sleep 30; done" ]
        command: ["/bin/bash", "-c", "--"]
        name: 
```

For some reason, the above may not always work and it is necessary to get the deployment file, modify it and apply -f <file> using kubectl