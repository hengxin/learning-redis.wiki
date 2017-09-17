## Install [`redis-py`](https://redislabs.com/lp/python-redis/)

```
sudo apt install python-pip % if you don't have one
sudo pip install redis
```

***Note:*** If [`python3` is needed](https://stackoverflow.com/a/36146645/1833118), type

```
sudo apt install python3-pip % if you don't have one
sudo pip3 install redis
```

## Simple Usages

```
import redis

r = redis.Redis(
    host = '127.0.0.1',
    port = 6379)

r.set('redis', 'redis-py')
val = r.get('redis')
print(val)

r.save()
```
