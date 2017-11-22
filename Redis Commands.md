## Connections
- `redis-cli -p <port>`
- `shutdown`
- `quit`

## Authentication
- `redis-cli -a <pwd>`

## Info.
- `info`: for full information

```
redis-cli -p 6380 info server | egrep "process_id|tcp_port|config_file"
```

- `info replication`: for information about replication

For a master, it may be:

```
# Replication
role:master
connected_slaves=1
slave0:ip=127.0.0.1, port=6380, state=online, offset=710734, lag=0
...
```

For a slave, it may be:

```
# Replication
role:slave
master_host:127.0.0.1
master_port:6379
...
connected_slaves=0
...
```
