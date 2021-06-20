## K8S Cluster creation

In order to be able to control the cluster on which the CNF is deployed, it is necessary to create a VIM Target for each Kubernetes cluster

```
osm k8scluster-add --creds /home/francisco/kube-osm.config --version v1 --vim devstack-vim --k8s-nets '{"net1": "external"}' k8s-test --description "Test cluster"
```

## VNF Package

The Helm Chart to deploy is specified in the `helm-chart` property under `kdu`. It may reference a `repo/name` or the name of an embedded chart under the directory `helm-chart-v3s`.

```
  kdu:
  - name: nginxDeployment
    helm-chart: nginx
    helm-version: v3
```

See examples of VNF and NS packages in the code.

```
osm vnfpkg-create  '/home/francisco/osm-tests/descriptors/exampleCNF/exampleCNF_knf'
osm nspkg-create '/home/francisco/osm-tests/descriptors/exampleCNF/exampleCNF_ns'  
osm k8scluster-add --creds /home/francisco/kube-osm.config --version v1 --vim devstack-vim --k8s-nets '{"net1": "external"}' k8s-test --description "test cluster"

# 
osm ns-create --ns_name nginxNS --nsd_name nginx_ns --vim_account devstack-vim --config '{vld: [ {name: mgmtnet, vim-network-name: external} ] }' --config_file /home/francisco/osm-tests/descriptors/exampleCNF/exampleCNF_ns/params/params.yaml

osm ns-action --action_name upgrade --vnf_name openldap --kdu_name ldap --params '{"replicaCount":"3",}' ldap

```

The file passed as --config_file may contain overrides, and parameters used as values.yaml in the property `additionaParamsForVnf.additionalParamsForKdu[additionalParams]`

```
k8s-namespace: osm-test-ns
vld:
- name: mgmtnet
  vim-network-name: mgmt
additionalParamsForVnf:
- member-vnf-index: openldap
  additionalParamsForKdu:
  - kdu_name: ldap
    additionalParams:
      replicaCount: 1
      image:
        repository: osixia/openldap
        tag: 1.2.4
        pullPolicy: IfNotPresent
      service:
        ldapPort: 389
        type: ClusterIP
      env:
        LDAP_ORGANISATION: "Example Inc."
        LDAP_DOMAIN: "example.org"
        LDAP_BACKEND: "hdb"
        LDAP_TLS: "true"
        LDAP_TLS_ENFORCE: "false"
        LDAP_REMOVE_CONFIG_AFTER_SETUP: "true"
      logLevel: info
```
