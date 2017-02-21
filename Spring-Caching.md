http://www.baeldung.com/spring-cache-tutorial

* **ORM Caching** - Reduce database access. Hibernate does it using Primary Caching or support from Secondary caching like ehCache
* **Spring Caching** - Reduce function invocation. 

Certain functions return same data for same inputs. Suppose you are aware of this fact about a function. These functions are best candidate for caching. What Spring Caching provides is - the function won't be invoked & result will be obtained. 

##Annotations
###@EnableCaching
This annotation make the project ready for caching functionality

###@Cacheable
* Prevent re-invocation of same function with same parameter.
* Caches function argument corresponding to function name. And, also the return value of the function.
* Next time when function is invoked, it first checks if the same function was invoked with same arguments.
* If it was, use the same return value.
* Argument is cache name, name of the cache region where cached information will be stored.
* This isolates different cache thus improving performance & modularity

###Code Details
* getBookByISBN - returns new book for first time & returns the same allocated book for next time onwards.

###AppRunner
* Implements command line runner.
* The code mentioned in run() gets executed.

###@CacheEvict

Now, what would be the problem with making all methods @Cacheable?

The problem is size – we don’t want to populate the cache with values that we don’t need often. Caches can grow quite large, quite fast, and we could be holding on to a lot of stale or unused data.

The @CacheEvict annotation is used to indicate the removal of one or more/all values – so that fresh values can be loaded into the cache again:

@CacheEvict(value="addresses", allEntries=true)
public String getAddress(Customer customer) {...}

@CachePut
* If the cache previously contained a mapping for this key, the old value is replaced by the specified value.
* This above thing doesn't happen with @Cacheable