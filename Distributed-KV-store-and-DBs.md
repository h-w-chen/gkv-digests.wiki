# Distributed KV Store

KV store, a.k.a. key-value database, is a type of data software program that stores data as a set of unique identifiers, each of which has associated value. This data pairing is known as key-value pair, or k-v in short. Typical ops it supports are get, put. See [DB-Engines Ranking of Key-value Stores](https://db-engines.com/en/ranking/key-value+store).

KV stores, due to its simplicity (only cares for single primary key, no complex aggregation), are very fast for read and write operations. KV store is very flexible too, no rigid constraints are imposed upon value by KV store itself. 

One common use case of KV store is in-,e,ory data caching to speed up applications by minimizing reads and writes to slower disk-based systems.

A distributed KV store manages data at scale, spanning to multiple computers working together, able to hold more data than single host does(larger scalability). Properly designed distributed KV stores also provide better performance and fault-tolerance (higher availability).

## Dynamo
"Always-on" Availability in the face of failures is the target of Dynamo KV store, at cost of consistency at certain failure scenarios. 

Dynamo makes use of object versioning of data to help resolve conflicts. Data is partitioned and replicated using consistnt hashing; consistency among replicas during updates is maintained by quorum-like technology and a decentralized replica synchhronization protocol.

__Dynamo KV stores is eventual consistent data store; all updates reach replica eventually.__

Dynamo uses gossip protocol to detect failed members. Storage nodes can be added and removed from Dynamo without manual partitioning or redistribution.

Dynamo KV store is used by internal services only in trusted environment. It should be able to scale up to hundreds of storage hosts.

* Query Model and Interface
read/write data by single key; data is relatively small (usually less than 1MB). No op spans multiple data items.
    * get(key) return list of objects with conflicting versions along with a context.
    * put(key, context, value), where context encodes system metadata about the value object including version. (todo: more detail of context)

* ACID Properties
No isolation; no grouped automicity; weak consistency.

* Latency
99.9$^{th}\%$ latency <300ms at peak client load of 500 request per second.

* Let application makes tradeoffs
    * Conflict Resolution
    application can have its own mechanism on read handles conflicts (as write are never rejected).

## Spanner
Not a KV store.
Synchronously replicated; externally-consistent distributed transaction;
Global scalable: millions of machines across hundreds of data centers, trillions of database rows;

* Data Model
temporal (timestamped) multi-version database; data is stored in schematized semi-relational tables. It supports SQL-based queries.
* Strong consistency: externally consistent (timestamp order == commit order)
    * __Serilizable__ transaction isolation
    * __Linearizable__ reads and writes
    * Many __shards__, each holding a subset of the data, atomic commit of transactions acrosss shards
    * __Read-only__ transactions require __no lock!__ (from mvcc-backed consistent snapshots)
* Global clock, with drift uncertainty
TrueTime API exposes clock uncertainty ($t_{earlist}, t_{latest}$)
* Commit wait ($2\times\epsilon$) is leveraged to do replication, 2PC
* Application controlled replication configurations
* Globally-consistent reads across the database at a timestamp

## ZippyDB
Distributed KV store, on top of RocksDB and Shard Management services, and ZooKeeper based configuration service.

Primary-Secondary-Follower roles

* Data Interface
put, get, delete (with batch variants);
list over keyprefix, and range delete
test-and-set-keyprefix
* Consistency
eventual consistency (with bounded staleness latency);
read-your-write;
strong consistency (linearizability);
* Transactional consistency
atomic read-modify-write ops on a set of keys


