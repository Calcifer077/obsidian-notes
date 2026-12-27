---
title: Amazon's Dynamo
source: https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html
created: 2026-12-26
tags:
  - database
---
> The source is from 2007, so many things would have changed.

**`Dynamo`** is internal technology developed at Amazon to address the need for an incrementally scalable, highly-available key-value storage system. The technology is designed to give its users the ability to trade-off cost, consistency, durability and performance, while maintaining high-availability.

**`Dynamo`** is internal and is used to power services like S3.

## Abstract 

The paper presents **`Dynamo`**, a highly available key-value storage system that Amazon's services uses to provide an "always-on" experience. To achieve this, **`Dynamo`** sacrifices consistency under certain failure scenarios. It makes extensive use of object versioning and application-assisted conflict resolution.

## 1. Introduction 

Amazon runs services that serves tens of millions customers at peaks times using tens of thousands of servers located in many data centers around the world. 

One of the lessons learned by Amazon is that the reliability and scalability of a system is dependent on how its application state is managed. Amazon uses a highly decentralized, loosely coupled, service oriented architecture consisting of hundreds of services. In this environment, there is a need for storage technologies that are always available. 

**`Dynamo`** is a highly available and scalable distributed data store. It is used to manage the state of services that have very high reliability requirements.

There are many services on Amazon that only need primary-key access to a data store. Services like best seller lists, shopping carts, customer preferences, etc. would not benefit from the common pattern of using a relational database. Dynamo provides a simple primary-key only interface to meet the requirements of these applications. 

> Why wouldn't these services benefit from RDBMS?
> Because they won't use everything given to us by the RDBMS. A very simple example of shopping cart. Say we want to fetch shopping cart for user 123, its a simple get operation. So services like joins, complex operations that are allowed are wasted. More explanation is present in [Amazon's Dynamo Background](Amazon's%20Dynamo.md#Background)

**`Dynamo`** uses a synthesis of well-known techniques to achieve scalability and availability. Data is partitioned and replicated using consistent hashing and consistency is facilitated by object versioning. The consistency among replicas during updates is maintained by a quorum-like technique and a decentralized failure detection and membership protocol. 

## 2. Background 

Amazon's e-commerce platform is composed of hundreds of services. Some of these services are stateless (i.e., services which aggregate responses from other services) and some are stateful (i.e., a service that generates its response by executing business logic on its state stored in persistent store). 

Traditionally systems store their state in relational databases. However, a relational database is a solution that is far from ideal. Most of these services only store and retrieve data by primary key and do not require the complex querying and management functionality offered by an RDBMS. This excess functionality requires expensive hardware and highly skilled personnel for its operation, making it a very inefficient solution. 

**`Dynamo`** has a simple key/value interface, is highly available with a clearly defined consistency window, is efficient in its resource usage. Each service that uses Dynamo runs its own Dynamo instances. 

### 2.1 System Assumptions and Requirements 

The storage system for this class of services has the following requirements:

- _Query Model:_ simple read and write operations to a data item that is uniquely identified by a key. State is stored as binary objects. No operation can span multiple data items and there is no need for relational schema. **`Dynamo`** targets applications that need to store objects that are relatively small (usually less than 1MB).
- _ACID Properties:_ ACID (*Atomicity*, *Consistency*, *Isolation*, *Durability*) is a set of properties that guarantee that database transactions are process reliably. Experience at Amazon shows that data stores that provide ACID guarantees tend to have poor availability. Dynamo targets applications that operate with weaker consistency if this results in high availability. Dynamo does not provide any isolation guarantees and permits only single key updates. 
- _Efficiency:_ **`Dynamo`** has to be fast for almost every request, using ordinary cheap servers, and each team gets to tune it. 99.9th percentile requests must finish within the target time. 
- _Other Assumptions_: Dynamo is used only by Amazon's internal services. So there is no Authentication or authorization. 

### 2.2 Service Level Agreements (SLA)

Clients and services engage in a Service Level Agreement, a formally negotiated contract where a client and a service agree a several system-related characteristics, which most prominently include the client's expected request rate distribution for a particular API and the expected service latency under those conditions. 

Amazon uses 99.9th percentile which means that 999 out of 1000 requests should be completed within a specified threshold. 

### 2.3 Design Considerations 

Data replication algorithms used in commercial systems traditionally perform synchronous replica coordination in order to provide a strongly consistent data access interface. To achieve this level of consistency, these algorithms are forced to tradeoff the availability of the data under certain failure scenarios. For instance, rather than dealing with the uncertainty of the correctness of an answer, the data is made unavailable until it is absolutely certain that it is correct. 

For systems prone to server and network failures, availability can be increased by using optimistic replication techniques, where changes are propagated to replicas in the background, and concurrent, disconnected work is tolerated. The challenge with this approach is that it can lead to conflicting changes which must be detected and resolved. This process of conflict resolution introduces two problems: when to resolve them and who resolves them. **`Dynamo`** is designed to be an eventually consistent data store; that is all updates reach all replicas eventually. 

An important design consideration is to decide *when* to perform the process of resolving update conflicts, i.e., whether conflicts should be resolved during reads or writes. Many traditional data stores execute conflict resolution during writes and keep the read complexity simple. In such systems, writes may be rejected if the data store cannot reach all (or majority of)  the replicas at a given time. On the other hand, **`Dynamo`** targets the design space of an "always writeable" data store. For instance, the shopping cart service must allow customers to add and remove items even amidst network and server failures. This requirement forces us to push the complexity of conflict resolution to the reads in order to ensure that writes are never rejected. 

The next design choice is *who* performs that process of conflict resolution. This can be done by the data store or the application. If the conflict resolution is done by data store, it doesn't have much choice, but to use simple policies such as "last write wins". On the other hand, since the application is aware of the data schema it can decide on the conflict resolution method that is best suited for its client's experience. For instance, the application that maintains customer shopping carts can choose to "merge" the conflicting versions and return a single unified shopping cart. 

Other key principles embraced in the design are:

- _Incremental scalability:_ **`Dynamo`** should be able to scale out (add new nodes) at any time, with minimal impact.
- _Symmetry:_ Every node in **`Dynamo`** should have the same set of responsibilities as its peers; there should be no distinguished node that takes extra roles.
- _Decentralization:_ An extension of symmetry, the design should favor decentralized peer-to-peer techniques over centralized control. 
- _Heterogeneity:_ The system needs to be able to exploit heterogeneity in the infrastructure it runs on. e.g. the work distribution must be proportional to the capabilities of the individual servers. 

## 3. Related Work 

### 3.1 Peer to Peer Systems 

There are several peer-to-peer (P2P) systems that have looked at the problem of data storage and distribution. The first generation were called unstructured P2P networks where the overlay links between peers were established arbitrarily (randomly). There is no rule which tells which peer holds what data, so a query would have to flood the entire network to get the result. Than came the structured P2P systems or networks. These networks employ a globally consistent protocol to ensure that any node can efficiently route a search query to some peer that has the desired data. To reduce latency introduced by multi-hop routing, some P2P systems employ O(1) routing where each peer maintains enough routing information locally so that it can route requests to the appropriate peer within a constant number of hops.

### 3.2 Distributed File Systems and Databases 

Distributing data for performance, availability and durability has been widely studied in the file system and database systems community. Compared to P2P storage systems that only support flat namespaces, distributed file systems typically support hierarchical namespaces. 

**`Dynamo`** allows read and write operations to continue even during network partitions and resolves updated conflicts using different conflict resolution mechanisms. Distributed block storage systems like FAB split large size objects into smaller blocks and stores each block in a highly available manner. In comparison to these systems, a key-value store is more suitable in this case because: (a) it is intended to store relatively small objects (size < 1M) and (b) key-value stores are easier to configure on a per-application basis. 

Traditional replicated relational database systems focus on the problem of guaranteeing strong consistency to replicated data. Although strong consistency provides the application writer a convenient programming model, these systems are limited in scalability and availability. These systems are not capable of handling network partitions because they typically provide strong consistency guarantees. 

### 3.3 Discussion 

**`Dynamo`** differs from the aforementioned decentralized storage systems in terms of its target requirements.

- First, **`Dynamo`** is targeted mainly at applications that need an "always writeable" data store where no updates are rejected due to failures or concurrent writes. 
- Second, **`Dynamo`** is built for an infrastructure within a single administrative domain where all nodes are assumed to be trusted. 
- Third, **`Dynamo`** do not require support for hierarchical namespaces or complex relational schema (in dbms).
- Fourth, **`Dynamo`** is built for latency sensitive applications that require at least 99.9% of read and write operations to be performed within a few hundred milliseconds. To meet these requirements, **`Dynamo`** doesn't route requests through multiple nodes. This is because multi-hop routing increases variability in response times, thereby increasing the latency at higher percentiles. **`Dynamo`** can be characterized as a zero-hop DHT(Distributed Hash Table), where each node maintains enough routing information locally to route a request to the appropriate node directly.

## 4. System Architecture 

| **Problem**                        | **Technique**                                           | **Advantage**                                                                                                     |
| ---------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Partitioning                       | Consistent Hashing                                      | Incremental Scalability                                                                                           |
| High Availability for writes       | Vector clocks with reconciliation during reads          | Version size is decoupled from update rates.                                                                      |
| Handling temporary failures        | Sloppy Quorum and hinted handoff                        | Provides high availability and durability guarantee when some of the replicas are not available.                  |
| Recovering from permanent failures | Anti-entropy using Merkle trees                         | Synchronizes divergent replicas in the background.                                                                |
| Membership and failure detection   | Gossip-based membership protocol and failure detection. | Preserves symmetry and avoids having a centralized registry for storing membership and node liveness information. |
*Table: Summary of techniques used in Dynamo and their advantages*
### 4.1 System Interface 

**`Dynamo`** stores objects associated with a key through a simple interface: it exposes two operations: `get()` and `put()`. The `get(key)` operations locates the object replicas associated with the `key` in the storage system and returns a single object or a list of objects with conflicting versions along with a `context`. The `put(key, context, object)` operation determines where the replicas of the `object` should be placed based on the associated `key`, and writes the replicas to disk. The `context` encodes system metadata about the object that is opaque to the caller and includes information such as the version of the object. The context information is stored along with the object so that the system can verify the validity of the context object supplied in the put request. 

Dynamo treats both the `key` and the `object` supplied by the caller as an array of bytes. It applies a MD5 hash on the key to generate 128-bit identifier, which is used to determine the storage nodes that are responsible for serving the key.

### 4.2 Partitioning Algorithm 

One of the key design requirements for **`Dynamo`** is that it must scale incrementally. This requires a mechanism to dynamically partition the data over the set of nodes in the system. **`Dynamo`**'s partitioning scheme relies on consistent hashing to distribute the load across multiple storage hosts. 

In consistent hashing, servers or storage hosts are aligned in a circular manner, each with some id. When we wish to add some data to the system, we hash the its `key`. This hash is traversed clockwise until we find a hash (of a server) which is larger than the hash of the `key` and the value is stored here. Each server is responsible for hashes larger than the previous server's hash. The principle advantage of consistent hashing is that departure or arrival of a node only affects its immediate departure or arrival of a node only affects its immediate neighbors and other nodes remain unaffected.

The basic consistent hashing algorithm presents some challenges. First, the random position assignment of each node on the ring leads to non-uniform data and load distribution. Second, the basic algorithm is oblivious to the heterogeneity (some servers are more powerful than others) in the performance of nodes. To address these issues, **`Dynamo`** uses a variant of consistent hashing: instead of mapping a node to a single point in the circle, each node gets assigned to multiple points in the ring. To this end, **`Dynamo`** uses the concept of "virtual nodes". A virtual node looks like a single node in the system, but each node can be responsible for more than virtual node. When a new node is added to the system, it is assigned multiple positions in the ring.

Using virtual nodes has the following advantages:

- If a node becomes unavailable (due to failures or routine maintenance), the load handled by this node is evenly dispersed across the remaining available nodes.
- When a node becomes available again, or a new node is added to the system, the newly available node accepts a roughly equivalent amount of load from each of the other available nodes.
- The number of virtual nodes that a node is responsible can decided based on its capacity, accounting for heterogeneity in the physical infrastructure.

### 4.3 Replication 

To achieve high availability and durability, **`Dynamo`** replicates its data on multiple hosts. Each data item is replicated at `N` hosts, where `N` is a parameter configured _"per-instance"_. Each key, `k`, is assigned to a coordinator node (where the data is stored). The coordinator is in charge of the replication of the data items that fall within its range. In addition to locally storing each key within its range, the coordinator replicates these keys at the N-1 clockwise successor nodes in the ring. 

![](../../assets/Pasted%20image%2020261227152618.png)

_Figure 1._

For above diagram, let's say `N` is 3, so any key present in range of `A` and `B`, it will be locally stored in `B` and replicated to `N - 1` successors which are `C` and `D`.

The list of nodes that is responsible for storing a particular key is called the `preference list`. `preference list` holds the list of servers that holds any key `k`. When we want to fetch a key, application will look through this list and when we are storing data, this preference list will be used, say that any server is offline, than they key will be stored in the next server that is available with a note saying that this key belongs to some other server which is currently offline, and the key will be passed as soon as the offline server become online again. The preference list for key is constructed by skipping positions in the ring to ensure that the list contains only distinct physical nodes. 

### 4.4 Data Versioning 

**`Dynamo`** provides eventual consistency, which allows for updates to be propagated to all replicas asynchronously. A `put()` call may return to its caller before the update has been applied at all the replicas, which can result in scenarios where a subsequent `get()` operation may return an object that does not have the latest updates. 

In Amazon shopping cart feature, the _"Add to cart"_ operation can never be forgotten. If the most recent state of the cart is unavailable, and a user makes changes to an older version of the cart, that change is still meaningful and should be preserved. When a customer wants to add an item to (or remove from) a shopping cart and the latest version is not available, the item is added to (or removed from) the older version and the divergent versions are reconciled later. 

In order to provide this kind of guarantee, **`Dynamo`** treats the result of each modification as new and immutable version of the data. It allows for multiple versions of an object to be present in the system at the same time. Most of the time, new versions subsume the previous version(s), and the system itself can determine the authoritative version (syntactic reconciliation (resolves structural and format differences)). However, version branching may happen, in the presence of failures combined with concurrent updates, resulting in conflicting versions of an object. In these cases, the system cannot reconcile the multiple versions of the same object and the client must perform the reconciliation (semantic reconciliation(resolves differences in actual meaning and business logic)).

**`Dynamo`** uses vector clocks in order to capture causality between different versions of the same object. A vector clock is effectively a list of (node, counter) pairs. One vector clock is associated with every version of every object. One can determine whether two versions of an object are on parallel branches or have a causal ordering, by examine their vector clocks. If the counters on the first object's clock are less-than-or-equal to all of the nodes in the second clock, then the first is an ancestor of the second and can be forgotten. Otherwise, the two changes are considered to be in conflict and require reconciliation.

In **`Dynamo`**, when a client wishes to update an object, it must specify which version it is updating. This is done by passing the context it obtained from an earlier read operation, which contains the vector clock information. If **`Dynamo`** receives a read request and there are multiple branches which can't be syntactically reconciled, it will return all the objects at the leaves, with the corresponding version information. Doing so will have reconciled the divergent versions and the branches are collapsed into a single new version. 

![](../../assets/Pasted%20image%2020261227162546.png)

A possible issue with vector clocks is that the size of vector clocks may grow if many servers coordinate the writes to an object. In practice, this is not likely because the writes are usually handled by one of the top N nodes in the preference list. In case of failures, the write can be handled by nodes that are not present in the preference list causing the vector clock to grow. In these scenarios, it is desirable to limit the size of vector clock. Amazon stores a timestamp in Dynamo. When the vector clock reaches a threshold (say 10), the oldest one is deleted. 

### 4.3 Execution of `get()` and `put()` operations 

Any storage node in **`Dynamo`** is eligible to receive client get and put operations for any key. In this section, we are looking at failure free environments. 

Both get and put operations are invoked using Amazon's infrastructure-specific request processing framework over HTTP. There are two strategies that a client can use to select a node: (1) route its request through a load balancer that will select a node based on load information, or (2) use a partition-aware client library that routes requests directly to the appropriate coordinator nodes. The advantage of the first approach is that the client does not have to link any code specific to **`Dynamo`** in its application, whereas the second strategy can achieve lower latency because it skips a potential forwarding step. 

A node handling a read or write operation is known as the _coordinator_. Typically, this is the first among the top N nodes in the preference list. If the request is received through a load balancer to a node which is not present in the preference list, it will pass the request to the top node in the list. 

Read and write operations involve the first N healthy nodes in the preference list, skipping over those that are down or inaccessible. 

> Preference list is just the next N - $1$ servers that are physical and available. 

To maintain consistency among its replicas, **`Dynamo`** uses a consistency protocol similar to those used in quorum systems. This protocol has two key configurable values: `R` and `W`. `R` is the minimum number of nodes that must participate in a successful read operation. `W` is the minimum number of nodes that must participate in a successful write operation. If the minimum number of nodes are not available, operation is not successful. Setting `R` and `W` such that $R + W > N$ yields a quorum-like system. In the model, the latency of a `get` (or `put`) operation is dictated by the slowest of the `R` (or `W`) replicas. For this reason, `R` and `W` are usually configured to be less than `N`, to provide better latency. 

Upon receiving a `put()` request for a key, the coordinator generates the vector clock for the new version and writes the new locally. The coordinator then sends the new version (along with new vector clock) to the N highest-ranked reachable nodes. If at least `W - 1` nodes respond then the write is considered successful.

Similarly, for a `get()` request, the coordinator requests all existing versions of data for that key from the N highest-ranked reachable nodes in the preference list for that key, and then waits for R responses before returning the result to the client. If the coordinator ends up gathering multiple versions of the data, it returns all the versions it deems to be causally unrelated. The divergent versions are then reconciled and the reconciled version superseding the current versions is written back.

>Quorum systems: define the minimum subset of nodes or votes required for a cluster to agree on a read, write, commit, or membership change. Instead of waiting for every node (which stalls if one crashes or slows down), you wait for a set large enough to overlap with other decisions and keep data consistent.
>
>Further reading: [Medium](https://medium.com/@sunny_81705/quorum-in-distributed-systems-37cbe17aae88)

### 4.6 Handling failures: Hinted Handoff 

If **`Dynamo`** used a traditional quorum approach it would be unavailable during server failures and network partitions, and would have reduced durability even under the simplest of failure conditions. To remedy this it does not enforce strict quorum membership and instead it uses a "sloppy quorum"; all read and write operations are performed on the first N _healthy_ nodes from the preference list, which may not always be the first N nodes encountered while walking the consistent hashing ring. 

Consider the example of **`Dynamo`** configuration given in Figure 1 (circle of nodes) with N = 3. In this example, if node `A` is temporarily down or unavailable during a write operation, than the data will be sent to the next available node which would be `D`. The replica sent to node `D` will contain a hint in its metadata which indicates that this data was meant for node `A`. Nodes that receive hinted replicas will keep them in a separate local database which are periodically scanned and if node `A` is found to be working fine, node `D` will sent the data back to node `A` and delete it from its own and confirmation. This make sure that the number of replicas in the system remains constant. This entire process is called hinted handoff. 

Using hinted handoff, **`Dynamo`** ensures that the read and write operations are not failed due to temporary node or network failures. Applications that need the highest level of availability can set `W` to $1$. The operation will only fail when the entire system is down. 

It is imperative (important) that a highly available storage system be capable of handling the failure of an entire data center(s). **`Dynamo`** is configured such that each object is replicated across multiple data centers. The preference list of a key is constructed such that the nodes are spread across multiple data centers which are connected through high speed network links. 

### 4.7 Handling permanent failures: Replicas synchronization

Hinted handoff works best if the system membership churn (to stir) is low and node failures are transient (lasting only for a short time). There are scenarios under which hinted replicas become unavailable before they can be returned to the original replica node. To handle this and other threats to durability, **`Dynamo`** implements an anti-entropy(uncertainty) (replica synchronization) protocol to keep the replicas synchronized.

To detect the inconsistencies between replicas faster and to minimize the amount of transferred data, **`Dynamo`** uses Merkle trees. A Merkle tree is a hash tree where leaves are hashes of the value of individual keys. Parent nodes higher in the tree are hashes of their respective children. The principle advantage of Merkle tree is that each branch of the tree can be checked independently without requiring nodes to download the entire tree or the entire data set.  Moreover, Merkle trees help in reducing the amount of data that needs to be transferred while checking for inconsistencies among replicas. For instance, if the hash values of the root of two trees are equal, then the values of the leaf nodes in the tree are equal and the nodes require no synchronization. If not, it implies that the values of some replicas are different. In such cases, the nodes may exchange the hash values of children and the process continues until it reaches the leaves of the trees, at which point the hosts can identify the keys that are “out of sync”. Merkle trees minimize the amount of data that needs to be transferred for synchronization and reduce the number of disk reads performed during the anti-entropy process.

**`Dynamo`** uses Merkle trees for anti-entropy as follows: Each node maintains a separate Merkle tree for each key range (the set of keys covered by a virtual node) it hosts. This allows nodes to compare whether the keys withing a key range are up-to-date. In this scheme, two nodes exchange the root of the Merkle tree corresponding to the key ranges that they host in common. Subsequently, using the tree traversal scheme described above the nodes determine if they have any differences and perform the appropriate synchronization action. The disadvantage with this scheme is that many key ranges change when a node joins or leaves the system thereby requiring the tree(s) to be recalculated. This issue is addressed in the following sections. 