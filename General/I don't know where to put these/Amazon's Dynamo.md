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

