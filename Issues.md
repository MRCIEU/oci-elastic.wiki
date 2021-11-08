### Heap dumps filling up disk

Check the nodes

```
curl -X GET "localhost:9200/_cat/nodes?v=true"
```

See if any nodes are not connected and reboot them or restart elasticsearch

first remove any error dumps then restart elastic

```
sudo rm /var/lib/elasticsearch/java_*
service elasticsearch restart
```

### Lost FSS mount 

May notice this when running snapshots, and some shards fail with error:

`can not access /mnt/myfsspaths/fs1/path1/indices`  or similar:

To remount, login to the node with the lost mount and remount (note the address for the fss is `192.168.0.99`)

```
sudo mount 192.168.0.99:/myfsspaths/fs1/path1/ /mnt/myfsspaths/fs1/path1/
```
### Shards not assigning

`curl -XGET 192.168.0.18:9200/_cluster/allocation/explain?pretty`

### Unbalanced nodes

Not sure about this one. Sometimes nodes are unbalances which can cause issues with some nodes hitting disk watermark early. 

Check the node allocation and load:

```
curl -X GET "192.168.0.18:9200/_cat/allocation?v&s=node"
curl -X GET "192.168.0.18:9200/_cat/nodes?v"
```

Can check cluster settings:

```
curl -XGET "http://192.168.0.18:9200/_cluster/settings?pretty"
{
  "persistent" : {
    "cluster" : {
      "routing" : {
        "rebalance" : {
          "enable" : "all"
        }
      }
    },
    "xpack" : {
      "monitoring" : {
        "collection" : {
          "enabled" : "true"
        }
      }
    }
  },
  "transient" : { }
}
```

If rebalance not enabled, can add it:

`curl -XPUT "192.168.0.18:9200/_cluster/settings"  -H 'Content-Type: application/json' -d '{"persistent" : {"cluster.routing.rebalance.enable" : "all" }}'`

### Nodes hitting watermark

Default setting is 85% disk, if a node hits this it will no longer add data. 
Can modify this - https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-cluster.html#disk-based-shard-allocation

```
curl -X PUT "192.168.0.18:9200/_cluster/settings" -H 'Content-Type: application/json' -d' {"transient": {"cluster.routing.allocation.disk.watermark.low": "90%"}}'
```

Check the settings

```
curl -X GET "192.168.0.18:9200/_cluster/settings?pretty"
```

#### Retry failed shard allocations

```
curl -XPOST '192.168.0.18:9200/_cluster/reroute?retry_failed&pretty'
```

### Too many shards

Can shrink indexes by creating new index and resharding - https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-shrink-index.html

Or, can create new index and merge multiple smaller indexes into this

##### Merge

Drop replicas

```
curl -X PUT "192.168.0.18:9200/logstash*/_settings?pretty" -H 'Content-Type: application/json' -d'
{
  "settings": {
    "index.number_of_replicas": 0
  }
}
'
```

Create new index

```
curl -XPUT '192.168.0.18:9200/logstash-merge-2020?pretty' -H 'Content-Type: application/json' -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 5
        }
    }
}
'
```

Merge indexes into this

```
curl -XPOST '192.168.0.18:9200/_reindex?pretty' -H 'Content-Type: application/json' -d'
{
    "conflicts": "proceed",
    "source": {
        "index": "logstash-6*2020*"
    },
    "dest": {
        "index": "logstash-merge-2020",
        "op_type": "create"
    }
}
'
```

Check all the shards are in the new index

```
curl -X GET "192.168.0.18:9200/logstash-6*2020*/_count?pretty"
curl -X GET "192.168.0.18:9200/logstash-merge-2020/_count?pretty"
```

Delete the old indexes

```
curl -X DELETE "192.168.0.18:9200/logstash-6*2020*"
```

##### Shrink

First, remove replicas, move all shards to same node, and make read only

```
curl -X PUT "192.168.0.18:9200/logstash*/_settings?pretty" -H 'Content-Type: application/json' -d'
{
  "settings": {
    "index.number_of_replicas": 0,
    "index.routing.allocation.require._name": "esmasternode0.privad1.ociesvcn.oraclevcn.com",
    "index.blocks.write": true
  }
}
'
```

Check cluster

```
curl -X GET "192.168.0.18:9200/_cluster/health?pretty"
```

Would then need to loop through each index and shrink.

### Result window is too large

Message

```
werkzeug.exceptions.ServiceUnavailable: 503 Service Unavailable: RequestError(400, 'search_phase_execution_exception', 'Result window is too large, from + size must be less than or equal to: [10000] but was [100000]. See the scroll api for a more efficient way to request large data sets. This limit can be set by changing the [index.max_result_window] index level setting.'
```

By default the `max_result_window` value is set to 10k. We allow search results up to 100k, so this error message may refer to an index that hasn't been updated. 

To do this:

```
curl -XPUT "http://192.168.0.18:9200/index_name/_settings" -H 'Content-Type: application/json' -d '{ "index" : { "max_result_window" : 100000 } }'
```

Check the new index settings

```
curl -X GET "192.168.0.18:9200/index_name?pretty"
```