If you want to use Redis and java library Jedis to control resources and locks between threads and processes, take a look into this library.  
It contains the next distributed synchronization classes:
- Locks
- Semaphores
- CountDownLatch

All classes have tests, unit and functional ones. You can test the latter ones by activating them and configuring your own redis server, to test that all the classes work properly in theory and practice.


##### Rationale and example of use of an interruping lock:  

Imagine you have a file in a shared folder that many processes want to write.  
1. A distribute lock on Redis will do it.  
1. You create the lock and set a timeout, with the same data to all the threads and processes.   
1. When the lock is granted to a process it begins to write on the file.  
1. When the lock expires, another process can write.   
1. **But the first process can, and will, continue be writing to the file**. You must interrupt this first thread, or errors will follow.  
 - Becuse the value on redis will expire and allow other threads to take the lock, but the java process will not be affected by a expiration on redis server !  

The interrupting lock uses a background thread that will interrupts the main writing thread when the lease time is out, allowing the other threads to access the resouce. The redis instance that hold the lock will expire the lock variable, so other threads can be granted to the lock.  

### Semaphore

Redis based semaphore that works like a normal Java semaphore but it is distributed, works in different threads and processes that can access a redis server.  
A semaphore with the same name on different threads/processes shares the same number on permits on any moment.

The class ``JedisSemaphore``, like the standard Java one, is the one that implements the semaphore.
  

### CountDownLatch

A Redis based countDownLach, that makes threads wait until a counter reaches zero; then all threads are enabled to continue.  

It is inited with a given count. The threads (of different processes) halts on the wait method until the count reaches zero; to decrease the count the countDown() method is called.   
The class ``JedisCountDownLatch``, like the standard Java one, is the one that implements the functionality.

## Test 

The tests are done to check the most common use cases of the lock and the semaphore.    

The tests under functional packages are launched against a real redis instalation. You can configure them in the JedisTestFactory class, in the proper package.    
To make them run (by default are disbaled ) use the variable ``FUNCTIONAL_TEST_CYCLES``, by putting a value ditinct to zero. 