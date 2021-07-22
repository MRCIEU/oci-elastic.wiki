## Issues

#### Heap dumps filling up disk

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

#### Lost FSS mount 

Login to the node with the lost mount and remount (note the address for the fss is 192.168.0.99)

```
sudo mount 192.168.0.99:/myfsspaths/fs1/path1/ /mnt/myfsspaths/fs1/path1/
```