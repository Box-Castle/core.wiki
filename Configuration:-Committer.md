# Required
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
