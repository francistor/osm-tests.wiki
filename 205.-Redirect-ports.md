Install kubectl in the host

`sudo snap install kubectl --classic`

Copy the `.kube/config` file to the same location in the host

## GUI

Get the port in the local machine (80 remote, 8888 local)
`kubectl --namespace osm port-forward svc/light-ui 8888:80`

## Prometheus

`kubectl -n osm port-forward svc/prometheus 9090:9090`

## Monitoring
Local grafana in port 3000

`kubectl -n monitoring port-forward svc/osm-monitoring-grafana 3000:80`

## Debugging connectivity issues

```
kubectl run -n osm -it --rm busybox --image=busybox --restart=Never -- sh

kubectl run -n osm -it --rm curl --image=curl --restart=Never -- sh
```
