## [The Simplest Way](https://redis.io/download)
Download, extract and compile Redis with:

```
wget http://download.redis.io/releases/redis-4.0.1.tar.gz
tar xzf redis-4.0.1.tar.gz
cd redis-4.0.1
make
```

(Optionally,) you are encouraged to run `make test` at this moment.

In the `src` directory:
```
./redis-server	% start the Redis server
./redis-cli	% start the Redis client
```

## One More Step
- `sudo make install`: make sure that `/usr/local/bin` is in the PATH environment variable

It is equivalent to

```
sudo cp src/redis-server /usr/local/bin/
sudo cp src/redis-cli /usr/local/bin/
```

Now you can start Redis by typing
```
redis-server
redis-cli
```

## [In Production: Using `init_script` and `.conf`](https://redis.io/topics/quickstart)

```
sudo mkdir /etc/redis	% to store `.conf`
sudo mkdir /var/redis	% to store data

% `init_script`
sudo cp utils/redis_init_script /etc/init.d/redis_6379  % `utils` under the redis directory
sudo vi /etc/init.d/redis_6379		% modify `REDISPORT = 6379`

% `.conf`
sudo cp redis.conf /etc/redis/6379.conf % `redis.conf` under the redis directory
sudo mkdir /var/redis/6379	% working directory
sudo vi /etc/redis/6379.conf	
  % `daemonize = yes`
  % `port = 6379`  
  % `pidfile = /var/run/redis_6379.pid`
  % `logfile = /var/log/redis_6379.log` 
  % `dir = /var/redis/6379`

sudo update-rc.d redis_6379 defaults	% add the new Redis init script to all the default runlevels
```

Start redis:

```
sudo /etc/init.d/redis_6379 start
```

## [Installing Multiple Redis Servers](https://discuss.pivotal.io/hc/en-us/articles/206087627)

Suppose that we have installed `redis_6379`
and that we want to install another Redis server named `redis_6380` on port `6380`.
Following [the last section](https://github.com/hengxin/learning-redis/wiki/Installation#in-production-using-init_script-and-conf), we just need to make a copy of `init_script` and `.conf` for `redis_6379`:

```
% `init_script`
sudo cp /etc/init.d/redis_6379 /etc/init.d/redis_6380
sudo vi /etc/init.d/redis_6380	% modify `REDISPORT = 6380`

% working directory (DON'T FORGET!)
sudo mkdir /var/redis/6380	

% `.conf`
sudo cp /etc/redis/6379.conf /etc/redis/6380.conf
sudo vi /etc/redis/6380.conf
  % `daemonize = yes`
  % `port = 6379`  
  % `pidfile = /var/run/redis_6379.pid`
  % `logfile = /var/log/redis_6379.log` 
  % `dir = /var/redis/6379`
```

Now, start `redis_6380` and check info.:

```
sudo /etc/init.d/redis_6380 start

redis-cli -p 6380 info server | egrep "process_id|tcp_port|config_file"
```
