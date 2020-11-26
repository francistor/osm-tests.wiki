## Tips

Install microk8s with metallb enabled

Mark a storage class as default. This is needed by Juju

```
kubectl patch storageclass openebs-hostpath -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
storageclass.storage.k8s.io/openebs-hostpath patched
```


