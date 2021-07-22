### Register snapshot

```
curl -XPUT 'http://192.168.0.18:9200/_snapshot/igd' -H 'Content-Type: application/json' -d '{
    "type": "fs",
    "settings": {
        "location": "/mnt/myfsspaths/fs1/path1/",
        "compress": true
    }
}'
```

### Check it

```
curl -XGET 'http://192.168.0.18:9200/_snapshot/igd?pretty'
```

```
### Create snapshot (can specify indexes)

```
curl -XPUT '192.168.0.18:9200/_snapshot/igd/ukb-a?pretty' -H 'Content-Type: application/json' -d' {
     "indices": "ukb-a*",
     "ignore_unavailable": true,
     "include_global_state": false
}'
```

Check progress

```
curl -XGET '192.168.0.18:9200/_snapshot/igd/ukb-a/_status?pretty'
curl -XGET '192.168.0.18:9200/_snapshot/igd/ukb-a?pretty'
```

### Restore 


single
```
curl -XPOST '192.168.0.18:9200/_snapshot/igd/ukb-a/_restore?pretty'
```

with new index name
```
curl -XPOST '192.168.0.18:9200/_snapshot/igd/ukb-a/_restore?pretty' -H 'Content-Type: application/json' -d' {"rename_pattern": "(.+)","rename_replacement": "$1_v2"}'
```
 
loop
```
for i in {1..40}; do echo $i; curl -XPOST '192.168.0.18:9200/_snapshot/igd/'eqtl-a-$i'/_restore?pretty&wait_for_completion=true'; done
```

### Delete or stop a snapshot

```
curl -XDELETE '192.168.0.18:9200/_snapshot/igd/ukb-a'
```