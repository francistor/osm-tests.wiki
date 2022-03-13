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