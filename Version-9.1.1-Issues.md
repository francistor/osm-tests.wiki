## Non existing metrics

```
tcpdump -i any host n2 -v |grep "does not"

{"code": 404, "title": "Not Found", "description": "Metric network.outgoing.packets.rate does not exist"}[!http]
{"code": 404, "title": "Not Found", "description": "Metric network.incoming.packets.rate does not exist"}[!http]
{"code": 404, "title": "Not Found", "description": "Metric disk.read.requests.rate does not exist"}[!http]
{"code": 404, "title": "Not Found", "description": "Metric disk.write.requests.rate does not exist"}[!http]
{"code": 404, "title": "Not Found", "description": "Metric disk.read.bytes.rate does not exist"}[!http]
{"code": 404, "title": "Not Found", "description": "Metric disk.write.bytes.rate does not exist"}[!http]
```

## Stale lw-ui secret


## Changes in robot tests


### basic05

Replace
```
Test SSH Access With The New Password
    [Documentation]     Test SSH access with the new password configured via cloud-init.

    Variable Should Exist  ${vnf_ip_addr}  msg=IP address of the management VNF is not available
    Sleep  30s  Waiting ssh daemon to be up
    Test SSH Connection  ${vnf_ip_addr}  ${username}  ${new_password}  ${EMPTY}
```

with

```
Test SSH Access With The New Password
    [Documentation]     Test SSH access with the new password configured via cloud-init.

    Variable Should Exist  ${vnf_ip_addr}  msg=IP address of the management VNF is not available
    Wait until keyword succeeds  5m   10s  Test SSH Connection  ${vnf_ip_addr}  ${username}  ${new_password}  ${EMPTY}
```

## basic06

Replace

```
${rc}  ${stdout}=  Run and Return RC and Output  osm ns-op-show ${ns_operation_id} --literal | yq .operationState | tr -d \\"

# and

${rc}  ${stdout}=  Run and Return RC and Output  osm vnf-show ${vnf_id} --literal | yq .vdur[].name | tr -d \\"

```

with 

```
${rc}  ${stdout}=  Run and Return RC and Output  osm ns-op-show ${ns_operation_id} --literal | yq e .operationState - | tr -d \\"

# and

${rc}  ${stdout}=  Run and Return RC and Output  osm vnf-show ${vnf_id} --literal | yq e '.vdur[].name' - | tr -d \\"
```

Also, replace the 30 waiting time for ssh to be up with

```
${ssh_wait_time}  5min
${ssh_poll_time}  10s

# ...

    Wait until keyword succeeds   ${ssh_wait_time}  ${ssh_poll_time}   Test SSH Connection  ${vnf_1_ip_addr}  ${username}  ${password}  ${privatekey}
    Wait until keyword succeeds   ${ssh_wait_time}  ${ssh_poll_time}   Test SSH Connection  ${vnf_2_ip_addr}  ${username}  ${password}  ${privatekey}
```

## k8s_04-openldap

Requires a change in ns_lib.robot

Replace

```
# In keyword Get Vnf Kdu Replica Count
${rc}  ${stdout}=  Run and Return RC and Output  osm vnf-show ${vnf_id} --kdu ${kdu_name} | yq .config.replicaCount | tr -d \\"
```

with 

```
${rc}  ${stdout}=  Run and Return RC and Output  osm vnf-show ${vnf_id} --kdu ${kdu_name} | yq e '.config.replicaCount' - | tr -d \\"
```
