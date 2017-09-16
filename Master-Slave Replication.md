## [The Way with Restart](https://discuss.pivotal.io/hc/en-us/articles/205309278-How-to-setup-Redis-master-and-slave-replication)

We use `redis_6379` as the master and `redis_6380` a slave; [see here]().

### Configure `redis_6380`
```
sudo vi /etc/redis/redis_6380.conf

# slaveof <masterip> <masterport>
slaveof localhost 6379
# setting a slave to authenicate to a master
masterauth mypass	% not necessarily
```

### Configure `redis_6379`
```
sudo vi /etc/redis/redis/redis_6379.conf
requirepass mypass	% not necessarily
```

### Restart
```
sudo /etc/init.d/redis_6379 stop
sudo /etc/init.d/redis_6379 start
sudo /etc/init.d/redis_6380 stop
sudo /etc/init.d/redis_6380 start
```

## [The Way without Restart](https://discuss.pivotal.io/hc/en-us/articles/205309278-How-to-setup-Redis-master-and-slave-replication)
