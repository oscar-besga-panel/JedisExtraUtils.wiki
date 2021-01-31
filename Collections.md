On branch ``develop/mapper`` I'm trying to make a direct implementation on Redis of basic Java collections; like List, Map and Set.  
Each one links to the same type on redis, and all the operations on the collection are donde directly and synchronously to Redis.  
No data is stored in Java process (if possible), only on Redis.  
For the moment only List is implemented, but more tests are needed. So it is not production ready. 