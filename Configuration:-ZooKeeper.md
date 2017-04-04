# Required
### zookeeper.connect
*REQUIRED - This is a list of ZK nodes where each entry is an address:port combination*

This is the ZK cluster that Castle will use for [Castle cluster](Term-Definitions#castle-cluster) management.

# Optional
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

