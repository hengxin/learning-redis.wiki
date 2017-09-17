## Setting a Slave to Authenticate to a Master
Suppose that `redis_6379` is a master and `redis_6380` is one of its slaves.

```
sudo vi /etc/redis/redis/redis_6379.conf
requirepass mypass

sudo vi /etc/redis/redis_6380.conf
masterauth mypass
```
