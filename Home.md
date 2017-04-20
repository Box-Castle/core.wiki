At [Box](https://www.box.com/), we use Kafka as the central queuing/buffering component for a number of our data streams. Kafka serves as the buffer that can take on traffic bursts that might otherwise overwhelm downstream components. It also allows for flexibility with how we process and consume the data from multiple sources. Getting vast amounts of data into Kafka is easy. However, getting the data out in order to transform it and move it somewhere else is not as straightforward. Performing this operation in a robust manner ends up being a deceptively difficult problem with multiple gotchas that must be solved time and again by the code that is performing this consumption. This is where the Castle framework comes in. It allows engineers to write Committers that focus solely on data processing because the framework guarantees at least once delivery of all the messages in a Kafka stream to the committer code, which then has the sole responsibility of getting the messages to their final destination.

The Castle framework takes care of the following:
- at least once delivery of messages to committer code

- cluster definition and expansion / shrinking

- nodes going down and going back up

- task assignment

- position tracking in the source stream

- retrieving data efficiently

- easy debugging/configuration

- retry logic for transient failures

- continuous operation to get the latest data from the stream

- reduction of read traffic against Kafka via stream sharing between different committers

- handling changes in Kafka topics and partitions

- handling Kafka brokers going down

