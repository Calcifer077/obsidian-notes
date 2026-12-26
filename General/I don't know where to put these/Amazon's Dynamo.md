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
- _Efficiency:_ 