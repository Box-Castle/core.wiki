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




## ZooKeeper
### zookeeper.connect
*REQUIRED - This is a list of ZK nodes where each entry is an address:port combination*

This is the ZK cluster that Castle will use for [Castle cluster](Term-Definitions#castle-cluster) management.

## Committer
### committer.id
*REQUIRED - Must contain only alphanumeric characters, a dash (-), or underscore (_)*

The id should be human readable as it is used heavily in logging and metrics.  If you would like to have multiple versions of the exact same committer code running in Castle but doing slightly different things due to configuration, you can give each one a unique id.  For example, if you have written an Elastic Search committer but you have two separate Elastic Search clusters that you write to, you can create two configuration entries with different ids that connect to different clusters and subscribe to different streams but use the same factory class name to instantiate the exact same Elastic Search committer code.

### committer.factory.class.name
*REQUIRED*

A fully qualified path to a [Committer Factory](Committer-Factory) class that can create instances of the type of committer you would like.  The factory will be instantiated via reflection.

### committer.topic.regex
*REQUIRED/OPTIONAL - required if topic set is not specified, optional otherwise*

A regular expression that Castle will evaluate against all topics available in Kafka.  The topics which match the regular expression will be the topics that the committer subscribes to.  This configuration is required if the topics set is not specified, otherwise it can be omitted.  If both topic regex and topic set are specified, the topic regex is used.

### committer.topic.set
*REQUIRED/OPTIONAL - required if topic regex is not specified, optional otherwise*

A set of Kafka topic names that the committer will subscribe to.  This configuration is required if the topic regex is not specified, otherwise it can be omitted.  If both topic regex and topic set are specified, the topic regex is used.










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

## Committer
### committer.heartbeatCadence
*OPTIONAL - Optional Duration

*Default: None (disabled)*

Castle will call the the heartbeat() method of your Committer, along with any last known metadata, if the amount of time specified in heartbeatCadence passes **AND** no data is retrieved from Kafka.  This means that if the time between fetching consecutive batches is less than heartbeatCadence, the heartbeat() would never get called.  For example, if this is set to 5 minutes, but Castle fetches a batch from Kafka every 30 seconds, then heartbeat() is never called.  However, if this is set to 5 minutes, but Castle retrieves batches from Kafka every 31 minutes due to low volume, then the heartbeat() method would get called 6 times between fetches.

### committer.customConfig
*OPTIONAL - String->String map*

*Default: empty String->String map*

A map of String->String, this is configuration that can be given to your committer and it understands how to parse this map and the values in it, Castle does not interpret it in any way and just passes it to the constructor of the [Committer Factory](Committer-Factory).

### committer.numThreads
*OPTIONAL*

*Default: 32*

The number of threads in the execution context used for executing the code in the user committer.  Castle will create an execution context which uses a fixed thread pool with the number of given threads.  This context is used by Castle to call the committer code in a Future.  As a consequence of this, all user committer instances share this thread pool.  Tune it carefully to your parallelism needs and load.

### committer.initialOffset
*OPTIONAL - must be one of "oldest" or "latest"*

*Default: oldest*

The offset to use when the committer starts for the first time with no existing information about its offset in the stream.  Must be either oldest or latest.

### committer.offsetOutOfRangePolicy
*OPTIONAL - must be one of "useOldestOffset", "useLatestOffset", or "fail"*

*Default: use oldest*

The policy to use when Castle encounters an offset out of range exception while accessing a Kafka stream.  Must be one of: useOldestOffset, useLatestOffset, fail.  If fail is specified, the committer that encounters this error will be stopped, and no more messages will be processed.

### committer.parallelismFactor
*OPTIONAL*

*Default: 1*

The number of user committer instances that are hosted by a single [Committer Actor](Committer-Actor).  This setting allows you to get more parallelism out of your committers without modifying the number of partitions that a Kafka topic has.  By default, when a topic that the committer subscribes to has N partitions in Kafka, there will be N instances of Committer Actor that wraps a single instance of the committer across the Castle cluster.  If the committer writes to some target store, the maximum concurrent writes that are possible from the Castle cluster will be N.  Changing this setting to 2 will result in each Committer Actor wrapping two instances of the committer for a total of 2N committer instances across the Castle cluster.  Now the maximum number of concurrent writes possible against the target store is 2N.  

When the parallelism factor is set to K, each Castle Actor will create K instances of the committer. The Castle Actor then fetches a batch of messages from Kafka.  It will take that batch and split it into K equal sized sub batches and give one sub batch to each of the K committer instances.  It will then wait for all K committer instances to successfully commit their sub batch before considering the entire batch as having been successfully committed.  In other words, Castle will not keep track of partial commits of the original big batch fetched from Kafka, either the whole big batch is successfully committed by K committers, or none of it is.  And it will not fetch more messages from Kafka until all K committers have successfully committed their sub batch and the entire original batch is considered as having been successfully committed.

### committer.ParallelismFactorByTopic
*OPTIONAL - String->Int map*

*Default: empty map*

This is a Map of String to Int that allows a committer to specify a parallelism factor for specific topics only.  This setting overrides the setting specified in parallelism factor above.

### committer.CorruptMessagePolicy
*OPTIONAL - must be one of "skip", "retry", or "fail"

*Default: skip*

This setting defines what to do in the event that Castle encounters a corrupt message.  It must be on of: skip, retry, fail.

### committer.targetBatchSizePercent
*OPTIONAL - Double, must be in the range 0 to 1*

*Default: 0*

This setting specifies the target batch size % to fetch for this committer. When the value of this setting is non-zero, Castle will try to fill specified % of the batch by delaying the fetch if needed. The delay is computed based on sampled size of previous batches fetched. By default this feature is turned off (default batch size 0). In that case the committer will fetch as fast as possible with no delays.

### committer.samplingInterval
*OPTIONAL - Duration*

*Default: 60 seconds*

This setting is used only when targetBatchSizePercent is non-zero. The setting specifies the interval at which the batch sizes are sampled to compute the delay required to fill specified % of batchSize.

### committer.samplingSlots
*OPTIONAL - Int, must be > 1*

*Default: 20*

This setting is used only when targetBatchSizePercent is non-zero. It specifies the number of samples to use in order to compute the delay required to fill specified % of batchSize.

### committer.maxWaitTime
*OPTIONAL - Duration*

*Default: 5 minutes*

This setting is used only when targetBatchSizePercent is non-zero. It specifies the max delay before waiting to fetch the next batch.

### committer.discountFactor
*OPTIONAL - Double, must be between 0 and 1*

*Default: 0.8*

This setting is used only when targetBatchSizePercent is non-zero. The discount factor is used to reduce the computed delay based on number of full batches sampled. This ensures reduced delay before the next fetch when we start seeing an increase in the rate of data inflow.

### committer.fullBufferThresholdCount
*OPTIONAL - Int*

*Default: 3*

This setting is used only when targetBatchSizePercent is non-zero. It specifies the number of consecutive full buffers sampled after which we reduce the delay to 0 and go as fast as possible. This is crucial because sometimes if the samplingSlots is large, we may compute a delay based on historic samples which are too old. But actually the rate of data flow may have increased recently and we have started seeing consecutive full buffers. This is an indication that we should try to go as fast as possible to avoid lagging behind and also flush all the collected samples as they are no longer representative of the actual data flow rate.

### committer.emptyBufferThresholdCount
*OPTIONAL - Int*

*Default: 3*

This setting is used only when targetBatchSizePercent is non-zero. It specifies the number of consecutive empty buffers sampled after which we flush all collected batch size samples and start from scratch. This is necessary because if we have observed too many empty batches, it may lead to computing an unreasonably large delay.

