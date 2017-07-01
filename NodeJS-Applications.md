If you are using Node.js, you can use the node_redis module to interact with Redis. 

## NPM Module
Install `node_redis` with NPM.

## Steps
### Create the Redis Client
```javascript
var redis = require('redis');
var client = redis.createClient(); //creates a new client
```

### Connect
By default, redis.createClient() will use 127.0.0.1 and 6379 as the hostname and port respectively.  Thus, I you have to do this this:
```javascript
redis.createClient()
```

Using different port/host:
```javascript
redis.createClient(port, host)
```

Adding a callback:
```javascript
client.on('connect', function() {
    console.log('connected');
});
```
## Storing Key/Value Pairs
```javascript

```

## Storing Hashes
```javascript

```

## Storing Lists
```javascript

```


```javascript

```

## Storing Sets
```javascript

```

## References
* https://www.sitepoint.com/using-redis-node-js/
