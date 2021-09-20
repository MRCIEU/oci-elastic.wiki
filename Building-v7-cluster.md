### Edit elasticsearch.yml

Add:

`node.roles: [ data, master ]`

- not sure about `ingest`, was getting an error in the logs so added it to one node which seemed to help
- think this is needed for kibana monitoring

Remove:

```
node.master: true
node.data: true
node.ingest: true
```

### Set initial list of master nodes 

https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-bootstrap-cluster.html#modules-discovery-bootstrap-cluster

Think this just needs to be done on one node

```
cluster.initial_master_nodes:
  - esmasternodev30
  - esmasternodev31
  - esmasternodev32
  - esmasternodev33
  - esmasternodev34
  - esmasternodev35
  - esmasternodev36
  - esmasternodev37
  - esmasternodev38
  - esmasternodev39
```

### Edit kibana.yml

https://github.com/elastic/kibana/issues/40335

Replace `elasticsearch.url` with `elasticsearch.hosts`

### Register snapshot

```
curl -XPUT 'http://192.168.0.19:9200/_snapshot/igd' -H 'Content-Type: application/json' -d '{
    "type": "fs",
    "settings": {
        "location": "/mnt/myfsspaths/fs1/path1/",
        "compress": true
    }
}'
```

### Restore nodes

Took 36 hours to copy over snapshots from object store
Took >48 hours to restore snapshots including replicas