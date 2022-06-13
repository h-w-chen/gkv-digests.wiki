# Caching
Caching is storing frequently demanded things (usually at places closer to those asking for it) and serving the retrivals with the stored data - if the cached data is valid. Caching increases (read)access speed and decreases backend loads.

The major goals of caching are:
* High performance
* Adequate Consistency

Typical cache is provided as some high-speed data storage system (e.g. memory, local disk). Size of cache is limited; data in cache may be invalidated (stale).

In context of KV store, cache can be conceptually thought of as a hash table naturally. 

## Caching Interface
* Client API
    * data retrival: get(key) -> value (if data is in cache and valid)
* Cache update API
Commonly seen in other cache systems is put(key, value). However, this API is purposedly for invalidate/validate cached data, likely richer(more complicated) than the mere put(k, v).

## Cache Eviction
Well studied area; LRU and random eviction are pretty satisfactory policies. We may have bespoke policies, e.g. client-interest based retention policy.

## Cache Update
Cahce needs mechanisms to detect invalid data, to invalidate data, to validate (replenish) data. Various combinations have different level of consistencies and performance.
#### Stale Data Detection
* client forced
* TTL based
* client write op triggered
* backend update notiification based
#### Invalidate Stale Data
* mark data in cache as dirty, or
* directly remove data from cache
#### Validate Data
* cache is delivered with the latest version of data by others (e.g. KV-pair update notification, intercepted write op)
* cache initiates the update by fetch from backend, on stale detection or on next hit miss

