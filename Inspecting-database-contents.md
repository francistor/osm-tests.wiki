## Mongodb
Get a shell in the mongo pod (/bin/bash) or, better still directly the mongo command

```
kubectl --namespace osm exec -it mongodb-k8s-0 mongo

> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
osm     0.001GB

> use config
> show collections
> db.system.sessions.find({})
```

For instance, to get all the network services deployed

```
use osm
db.nsrs.find({}).pretty()
```

## Mysql
Get the root password and store it in a variable (it is inside the ro-db-secret). Then execute the mysql command in the mysql-0 pod

```
mysql_root_password=$(kubectl get secret ro-db-secret --namespace osm -o jsonpath="{.data.MYSQL_ROOT_PASSWORD}" | base64 --decode)

kubectl --namespace osm exec mysql-0 -it -- mysql -p$mysql_root_password
```

Now you can browse the tables

```
> show databases
> use mano_db
> select * from vms # shows all the virtual machines
```

## Kafka
Get a shell in the Kafka container and move to the kafka bins directory

```
kubectl –namespace osm -it kafka-0 /bin/bash
cd ./opt/kafka_2.11-1.0.2/bin

# List the topics
./kafka-topics.sh --zookeeper $KAFKA_ZOOKEEPER_CONNECT --list
```

## Zookeeper

Get a shell in the zookeper container and move to the bin directory

```
kubectl –namespace osm -it zookeeper-0 /bin/bash
cd bin
# Zookeper client
zkCli.sh
ls /brokers
get /brokers/topics/admin/partitions/0/state
get /consumers
```