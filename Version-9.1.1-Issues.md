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


