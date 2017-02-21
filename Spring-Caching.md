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

###Code Details
* getBookByISBN - returns new book for first time & returns the same allocated book for next time onwards.