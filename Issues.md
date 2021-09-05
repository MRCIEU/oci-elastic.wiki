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
