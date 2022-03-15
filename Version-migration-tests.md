# Robot tests utilities

## Add Keyword for retrieving management ns_id by Network Service Name

In ns_lib.robot

```
Get Ns Id
    [Arguments]   ${ns_name}

    Should Not Be Empty   ${ns_name}
    ${rc}   ${stdout}=   Run and Return RC and Output   osm ns-list | grep ${ns_name} | awk '{print $4}' 2>&1
    log   ${stdout}
    Should Be Equal As Integers   ${rc}   ${success_return_code}
    [Return]   ${stdout}
```

## Tag tests with `prepare`, `verify` and `cleanup`

And add this keyword, typically before "Get Vnf Id", which requires the ns_id

```
Get Ns Id
    [Tags]   verify
    ${id}=   Get Ns Id   ${ns_name}
    Set Suite Variable   ${ns_id}   ${id}
```

The output to ns_id in the keyword instantiating the service under test can be deleted (comment in the following snippet)

```
Instantiate Scaling Network Service
    [Tags]   prepare
    ${id}=  Create Network Service  ${nsd_name}  %{VIM_TARGET}  ${ns_name}  ${ns_config}  ${publickey}
    # Set Suite Variable  ${ns_id}  ${id}
```

# Migration of charmed osm

Initial installation failed because the service mongodb-k8s-endpoints was not up. This solved the issue

```
juju scale application mongodb-k8s 0
juju scale application mongodb-k8s 1
```

missing "a" in maria

```
mariadb_pod=$(microk8s.kubectl get pod -n osm | grep -i mariadb | tail -1 | awk -F" " '{print $1}')

microk8s.kubectl cp osm/$maridb_pod:/var/lib/mysql/backup.sql.gz backup.sql.gz
```

mongodb backup error (but not apparent, file was generated anyway)

```
juju run-action $mongodb_unit backup --wait -m osm
unit-mongodb-k8s-1:
  UnitId: mongodb-k8s/1
  id: "4"
  results:
    Stderr: "2022-03-13T12:25:14.681+0000\twriting admin.system.version to archive
      '/data/backup.archive'\n2022-03-13T12:25:14.684+0000\tdone dumping admin.system.version
      (1 document)\n2022-03-13T12:25:14.684+0000\twriting files.fs.chunks to archive
      '/data/backup.archive'\n2022-03-13T12:25:14.684+0000\twriting osm.ro_tasks to
      archive '/data/backup.archive'\n2022-03-13T12:25:14.685+0000\twriting files.fs.files
      to archive '/data/backup.archive'\n2022-03-13T12:25:14.686+0000\twriting osm.admin
      to archive '/data/backup.archive'\n2022-03-13T12:25:30.097+0000\t[........................]
      \ files.fs.chunks  0/1272  (0.0%)\n2022-03-13T12:25:30.107+0000\tFailed: archive
      writer: error getting count from db: connection() : dial tcp [::1]:27017: connect:
      connection refused / Mux ending but selectCases still open 4\n"
    copy:
      cmd: kubectl cp osm/mongodb-k8s-0:/data/backup.archive backup.archive
    restore:
      cmd: kubectl cp backup.archive osm/mongodb-k8s-0:/data/backup.archive
      juju: juju run-action mongodb-k8s/1 restore --wait
  status: completed
  timing:
    completed: 2022-03-13 12:25:33 +0000 UTC
    enqueued: 2022-03-13 12:25:12 +0000 UTC
    started: 2022-03-13 12:25:14 +0000 UTC
```

Correct run

```
uju run-action $mongodb_unit backup --wait -m osm
unit-mongodb-k8s-1:
  UnitId: mongodb-k8s/1
  id: "6"
  results:
    Stderr: "2022-03-13T12:27:53.485+0000\twriting admin.system.version to archive
      '/data/backup.archive'\n2022-03-13T12:27:53.488+0000\tdone dumping admin.system.version
      (1 document)\n2022-03-13T12:27:53.488+0000\twriting files.fs.chunks to archive
      '/data/backup.archive'\n2022-03-13T12:27:53.488+0000\twriting files.fs.files
      to archive '/data/backup.archive'\n2022-03-13T12:27:53.496+0000\twriting osm.admin
      to archive '/data/backup.archive'\n2022-03-13T12:27:53.496+0000\twriting osm.ro_tasks
      to archive '/data/backup.archive'\n2022-03-13T12:27:53.500+0000\tdone dumping
      osm.admin (3 documents)\n2022-03-13T12:27:53.500+0000\twriting osm.vnfrs to
      archive '/data/backup.archive'\n2022-03-13T12:27:53.506+0000\tdone dumping osm.ro_tasks
      (9 documents)\n2022-03-13T12:27:53.506+0000\twriting osm.k8sclusters to archive
      '/data/backup.archive'\n2022-03-13T12:27:58.393+0000\tdone dumping files.fs.files
      (589 documents)\n2022-03-13T12:27:58.393+0000\twriting osm.vnfds to archive
      '/data/backup.archive'\n2022-03-13T12:27:58.398+0000\tdone dumping osm.vnfrs
      (3 documents)\n2022-03-13T12:27:58.398+0000\twriting osm.nsrs to archive '/data/backup.archive'\n2022-03-13T12:28:00.332+0000\t[........................]
      \ files.fs.chunks  0/1272  (0.0%)\n2022-03-13T12:28:00.332+0000\t[........................]
      \ osm.k8sclusters     0/2  (0.0%)\n2022-03-13T12:28:00.332+0000\t\n2022-03-13T12:28:00.332+0000\t[########################]
      \ osm.k8sclusters  2/2  (100.0%)\n2022-03-13T12:28:00.332+0000\tdone dumping
      osm.k8sclusters (2 documents)\n2022-03-13T12:28:00.332+0000\twriting osm.nsds
      to archive '/data/backup.archive'\n2022-03-13T12:28:17.465+0000\t[........................]
      \ files.fs.chunks  0/1272  (0.0%)\n2022-03-13T12:28:17.474+0000\tdone dumping
      osm.nsds (2 documents)\n2022-03-13T12:28:17.474+0000\twriting osm.nslcmops to
      archive '/data/backup.archive'\n2022-03-13T12:28:17.474+0000\tdone dumping osm.nsrs
      (2 documents)\n2022-03-13T12:28:17.474+0000\twriting osm.ro_nsrs to archive
      '/data/backup.archive'\n2022-03-13T12:28:18.217+0000\t[........................]
      \ files.fs.chunks  0/1272  (0.0%)\n2022-03-13T12:28:18.218+0000\t[........................]
      \       osm.vnfds     0/2  (0.0%)\n2022-03-13T12:28:18.218+0000\t\n2022-03-13T12:28:18.218+0000\t[########################]
      \ osm.vnfds  2/2  (100.0%)\n2022-03-13T12:28:18.218+0000\tdone dumping osm.vnfds
      (2 documents)\n2022-03-13T12:28:18.218+0000\twriting osm.vim_accounts to archive
      '/data/backup.archive'\n2022-03-13T12:28:22.322+0000\t[........................]
      \ files.fs.chunks  4/1272  (0.3%)\n2022-03-13T12:28:22.464+0000\tdone dumping
      osm.vim_accounts (2 documents)\n2022-03-13T12:28:22.464+0000\twriting osm.alarms
      to archive '/data/backup.archive'\n2022-03-13T12:28:24.680+0000\tdone dumping
      osm.ro_nsrs (2 documents)\n2022-03-13T12:28:24.680+0000\t[........................]
      \ files.fs.chunks  36/1272  (2.8%)\n2022-03-13T12:28:24.681+0000\tdone dumping
      osm.nslcmops (2 documents)\n2022-03-13T12:28:24.689+0000\tdone dumping osm.alarms
      (0 documents)\n2022-03-13T12:28:26.477+0000\t[####....................]  files.fs.chunks
      \ 213/1272  (16.7%)\n2022-03-13T12:28:29.477+0000\t[####....................]
      \ files.fs.chunks  213/1272  (16.7%)\n2022-03-13T12:28:32.477+0000\t[####....................]
      \ files.fs.chunks  213/1272  (16.7%)\n2022-03-13T12:28:35.477+0000\t[######..................]
      \ files.fs.chunks  351/1272  (27.6%)\n2022-03-13T12:28:38.477+0000\t[#######.................]
      \ files.fs.chunks  421/1272  (33.1%)\n2022-03-13T12:28:41.477+0000\t[#######.................]
      \ files.fs.chunks  421/1272  (33.1%)\n2022-03-13T12:28:44.478+0000\t[#######.................]
      \ files.fs.chunks  421/1272  (33.1%)\n2022-03-13T12:28:47.477+0000\t[###########.............]
      \ files.fs.chunks  605/1272  (47.6%)\n2022-03-13T12:28:50.477+0000\t[############............]
      \ files.fs.chunks  641/1272  (50.4%)\n2022-03-13T12:28:53.477+0000\t[############............]
      \ files.fs.chunks  657/1272  (51.7%)\n2022-03-13T12:28:56.477+0000\t[#####################...]
      \ files.fs.chunks  1129/1272  (88.8%)\n2022-03-13T12:28:56.649+0000\t[########################]
      \ files.fs.chunks  1272/1272  (100.0%)\n2022-03-13T12:28:56.684+0000\tdone dumping
      files.fs.chunks (1272 documents)\n"
    copy:
      cmd: kubectl cp osm/mongodb-k8s-0:/data/backup.archive backup.archive
    restore:
      cmd: kubectl cp backup.archive osm/mongodb-k8s-0:/data/backup.archive
      juju: juju run-action mongodb-k8s/1 restore --wait
  status: completed
  timing:
    completed: 2022-03-13 12:28:57 +0000 UTC
    enqueued: 2022-03-13 12:27:51 +0000 UTC
    started: 2022-03-13 12:27:53 +0000 UTC

```

When executing `microk8s.kubectl delete namespaces osm`, error because it was already destroyed.

Disabling ingress. Remove the ".kubectl" part in the below commands

```
microk8s.kubectl disable ingress
microk8s.kubectl enable ingress
```

In this stage the ingress controller is still in the 0.33 version

`juju upgrade-controllers` just starts the process. Check when it ends.

juju status on network service model shows error

```
juju status
Model                                 Controller  Cloud/Region       Version  SLA          Timestamp
7c083048-f07c-44b5-ab5b-6f07d052e8b1  osm-vca     lxd-cloud/default  2.9.26   unsupported  12:55:51Z

App                    Version  Status   Scale  Charm            Store  Channel  Rev  OS      Message
app-vnf-5297a48d9a-z0           blocked      1  simple-ha-proxy  local  stable     1  ubuntu  Invalid SSH credentials.
app-vnf-c8ab9f1d1a-z0           blocked      1  simple-ha-proxy  local  stable     0  ubuntu  Invalid SSH credentials.

Unit                      Workload  Agent  Machine  Public address  Ports  Message
app-vnf-5297a48d9a-z0/0*  blocked   idle   1        10.233.45.191          Invalid SSH credentials.
app-vnf-c8ab9f1d1a-z0/0*  blocked   idle   0        10.233.45.201          Invalid SSH credentials.

Machine  State    DNS            Inst id        Series  AZ  Message
0        started  10.233.45.201  juju-7e3d6e-0  bionic      Running
1        started  10.233.45.191  juju-7e3d6e-1  bionic      Running

```

The old ingress version was installed (0.33). I had to disable and enable again "ingress" in microk8s

The ingresses had no ingressClassName. I had to add spec.ingressClassName: public

After the migration, lcm shows the following error continuously

```
Group Coordinator Request failed: [Error 15] CoordinatorNotAvailableError
```

The proxy charms are in blocked state and showing `invalid SSH credentials `error.

kube-system                        tiller-deploy-575fcb6dfd-2kssz                0/1     ImagePullBackOff   0          125m




