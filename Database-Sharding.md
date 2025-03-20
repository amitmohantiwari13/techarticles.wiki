# **What is Database Sharding**

Database sharding is process for storing large amount of data across multiple machines. In this process data is split into multiple chunks, called shards.

# Sharding Strategies

**Range-based Sharding** - Data is divided based on value ranges of a sharding key.

Pros
* Simple to implement and understand 
* Easy to query ranges of data.

Cons :
* Risk of hotspots if most data falls into a particular range.
* Uneven distribution over time.

**Hash-based Sharding** - A hash function is applied to the sharding key and the result decides the shard.

Pros
* Avoids hotspots.
* Even distribution of data

Cons
* Difficult to do range queries
* Re-sharding (adding/removing shards) is complex.
Data movement is costly when scaling.

**Geo-based Sharding (or Location-based)** - Data is sharded based on geographic location.

Pros
* Optimized latency.
* Complies with data residency regulations (like GDPR).

Cons 
* Cross-region queries are slow and complex.
* Balancing load can be tricky if regions have uneven traffic

**Feature-based (or Entity-based) Sharding** - Different features or services use separate shards.

Pros
* Decouples unrelated datasets.
* Scales different services independently.

Cons
* Complex queries that need to join data across shards can get messy.
* Cross-feature transactions are slow

**Directory based sharding(Lookup table)**  - A mapping table keeps track of which data resides on which shard.

Pros:
* Complete control over data placement.
* Flexibility to move data easily.

Cons:
* The directory can become a single point of failure.
* Extra lookup step in every query.

## How to choose the right sharding strategy: 

**Workload:** Is it read-heavy? Write-heavy? Range queries?

**Growth patterns:** Will data grow evenly?

**Query patterns:** Will you mostly fetch by ID or do complex joins?

**Scalability needs:** How often will you add shards?

**Geography:** Are there location constraints?
