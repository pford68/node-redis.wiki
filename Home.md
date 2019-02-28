Redis is a fast and efficient in-memory key-value store. It is also known as a data structure server, as the keys can contain strings, lists, sets, hashes and other data structures. 

## Installing Redis
### Homebrew
```bash
brew install redis
```

### Manual
* Download redis and unpack it.
* cd into $REDIS_INSTALL_HOME
* Run `make`
* Run `make test`
* Run `make install` to install into `/usr/local/bin`

### Production Systems: Linux
Installing as a background daemon that starts when the system starts.
```bash
% cd utils
% ./install_server.sh
```
The script will ask you a few questions and will setup everything you need to run Redis properly as a background daemon that will start again on system reboots.

You'll be able to stop and start Redis using the script named /etc/init.d/redis_<portnumber>, for instance /etc/init.d/redis_6379.


## Using Redis
* Start the Redis Server: type `redis-server`
* For the Redis shell, type `redis-cli`.


### PM2
On Mac OS X, I actually have `pm2` manage Redis.  Thus, the Redis server is always on.


## References
* https://github.com/antirez/redis
* https://redis.io/documentation
