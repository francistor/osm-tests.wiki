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