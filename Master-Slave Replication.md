We use `redis_6379` as the master and `redis_6380` a slave; [see here](https://github.com/hengxin/learning-redis/wiki/Installation#installing-multiple-redis-servers).

## [The Way via `.conf` with Restart](https://discuss.pivotal.io/hc/en-us/articles/205309278-How-to-setup-Redis-master-and-slave-replication)

### Configure `redis_6380`
```
sudo vi /etc/redis/redis_6380.conf

# slaveof <masterip> <masterport>
slaveof 127.0.0.1 6379	
```

***Note:*** `localhost` sometimes does not work!

### Restart
```
sudo /etc/init.d/redis_6379 stop
sudo /etc/init.d/redis_6379 start
sudo /etc/init.d/redis_6380 stop
sudo /etc/init.d/redis_6380 start
```

### (Optional) Setting a Slave to Authenicate to a Master
Please [see here](https://github.com/hengxin/learning-redis/wiki/Authentication).

## [The Way via `redis-cli` without Restart](https://discuss.pivotal.io/hc/en-us/articles/205309278-How-to-setup-Redis-master-and-slave-replication)

Simply run

```
redis-cli -p 6380 slaveof 127.0.0.1 6379
```

Check info:
```
redis-cli -p 6379 info replication
redis-cli -p 6380 info replication
```

Stop replication:
```
redis-cli -p 6380 SLAVEOF no one
```
