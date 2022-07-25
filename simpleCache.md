A SimpleCache is a cache that stores all the data in redis, having none to little data in local.
If some processes/threads use SimpleCache with the same name, they all retrieve the same data from redis.

