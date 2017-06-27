# Required
## Core
### castle.namespace
*REQUIRED - Must contain only alphanumeric characters, a dash (-), or underscore (_)*

The namespace serves two purposes:
  1. Defines a [Castle cluster](Term-Definitions#castle-cluster) in ZK 
  1. Used in the Kafka consumer offset tracking API to differentiate different Castle cluster instances

All Castle related ZK nodes will be a child of the [root](../wiki/Configuration:-ZooKeeper#zookeeperroot) combined with the namespace in the form:
```
/{root}/{namespace}/
```
The combination of the root with the namespace setting defines a single Castle cluster.  All Castle processes that share the same root and namespace definition are considered to be part of the same cluster.  Multiple Castle clusters can share the same ZK server if they define unique roots or namespaces.

When keeping track of offsets, each Castle cluster keeps track of only its own offsets even if the committer and source Kafka clusters it connects to are identical.  Imagine we have two Castle clusters with namespace Foo and namespace Bar.  They both connect to the same Kafka cluster X, and they both run committer Y.  The namespace allows us to keep track of offsets for committer Y separately for Castle cluster Foo and for committer Y running in castle cluster Bar.  If the Foo cluster was at offset 1,000 for some topic and partition for committer Y and then went down for 2 hours, when it comes back up it will pick up again at offset 1,000. In the meantime, the Bar cluster may have already moved on to offset 600,000 for that same topic, partition, and committer Y combination reading from the exact same Kafka cluster.

### castle.brokers
*REQUIRED - This is a list where each broker is an address:port combination*

List of Kafka brokers from the Kafka cluster that Castle will read from.  This should be a set of several brokers to ensure Castle can connect to the Kafka cluster even if some brokers go down




# ZooKeeper
## Required
### zookeeper.connect
*REQUIRED - This is a list of ZK nodes where each entry is an address:port combination*

This is the ZK cluster that Castle will use for [Castle cluster](Term-Definitions#castle-cluster) management.






# Optional
## Core
### castle.cacheSizeInBytes
*OPTIONAL - Bytes, must be an integer*

*Default: 1,073,741,824 bytes (1 GiB)*

This is the amount of memory Castle will use for caching messages it gets from Kafka.  It is an approximate number as some data structure calculations take place with roundoff errors and some imprecision around header information, but its good enough at the 1 GiB+ range.  The local cache only matters if two or more committers are consuming data from the same topic and can take advantage of the local cache after the message is fetched by one of the committers.  If you are using Castle with just one committer, you can set this number to 1 KiB. 

### castle.bufferSizeInBytes
*OPTIONAL - Bytes, must be an integer*

*Default: 4,194,176 bytes (4 MiB - 128 bytes)*

This is the maximum number of bytes Castle will retrieve in a single batch fetch from Kafka.  If you are targeting this number to be a multiple of N megabytes, subtract 128 bytes for some efficiency gains in memory block allocation / garbage collection.  **WARNING** this number **MUST** be higher than the number specified in the _message.max.bytes_ setting of Kafka's _server.properties_ or topic specific configuration overrides. This buffer size has an impact on total network throughput and you might need to tweak it for your specific configuraiton.

### castle.gracefulShutdownTimeout
*OPTIONAL - Finite duration*

*Default: 10 seconds*

When Castle receives a graceful shutdown request, this is the amount of time it will give to each Committer to perform its graceful shutdown before forcefully shutting it down and exiting.  See: close() in the Committer API.

### castle.brokerTimeout
*OPTIONAL - Finite duration*

*Default: 60 seconds*

The amount of time that must pass before Castle considers its connection to a Kafka broker to have timed out.

## ZooKeeper
### zookeeper.root
*OPTIONAL - Must contain only alphanumeric characters, a dash (-), or underscore (_)*

*Default: castle*

All Castle related ZK nodes will be a child of this root path combined with the [namespace](../wiki/Configuration:-Core#castlenamespace) in the form:
```
/{root}/{namespace}/
```
The combination of the root with the namespace defines a single [Castle cluster](Term-Definitions#castle-cluster).  All Castle processes that share the same root and namespace definition are considered to be part of the same cluster.

### zookeeper.sessionTimeout
*OPTIONAL - Duration*

*Default: 60 seconds*

The amount of time that must elapse before Castle considers its session with ZK to have timed out.

### zookeeper.connectionTimeout
*OPTIONAL - Duration*

*Default: 15 seconds*

The amount of time that must elapse before Castle considers its connection with ZK to have timed out.

### zookeeper.initialConnectTimeout
*OPTIONAL - Duration*

*Default: 30 seconds*

The amount of time that must elapse before Castle considers the initial connection with ZK to have timed out.

