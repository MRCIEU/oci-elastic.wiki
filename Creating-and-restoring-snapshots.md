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


### Create snapshot 

All:

```
curl -XPUT '192.168.0.18:9200/_snapshot/igd/22-07-21?pretty' -H 'Content-Type: application/json' -d '{
    "indices": "bbj*,ebi*,eqtl*,finn*,ieu*,met*,prot*,ubm*,ukb*,logstash*", 
    "ignore_unavailable":true,
    "include_global_state": false
}'
```

Separate:

```
curl -XPUT '192.168.0.18:9200/_snapshot/igd/bbj?pretty' -H 'Content-Type: application/json' -d' {"indices": "bbj*", "ignore_unavailable":true,"include_global_state": false}'
....
```

Check progress

```
curl -XGET '192.168.0.18:9200/_snapshot/igd/22-07-21/_status?pretty'
curl -XGET '192.168.0.18:9200/_snapshot/igd/22-07-21?pretty'
```

### Restore 

- note, if snapshots created in different environment, may need to change permissions before restoring

```
sudo chmod -R 755 *
```

single
```
curl -XPOST '192.168.0.18:9200/_snapshot/igd/22-07-21/_restore?pretty'
```

with new index name
```
curl -XPOST '192.168.0.18:9200/_snapshot/igd/22-07-21/_restore?pretty' -H 'Content-Type: application/json' -d' {"rename_pattern": "(.+)","rename_replacement": "$1_v2"}'
```
 
loop
```
for i in {1..40}; do echo $i; curl -XPOST '192.168.0.18:9200/_snapshot/igd/'eqtl-a-$i'/_restore?pretty&wait_for_completion=true'; done
```

### Delete or stop a snapshot

```
curl -XDELETE '192.168.0.18:9200/_snapshot/igd/22-07-21'
```

### Copy/download from/to object store

```
oci os object bulk-upload -bn bucket-20210722-1207 --src-dir /mnt/myfsspaths/fs1/path1/
oci os object bulk-download -bn bucket-20210722-1207 -ns ieup4 --download-dir /mnt/myfsspaths/fs1/path1/
```

- note, `bulk_download` takes around ~24 hours per 10TB.
