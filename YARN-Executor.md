YARN implementation of [Executor](https://github.com/anaderi/openlab_ship_proto/wiki/architecture-overview) consists of the following roles:
  * Senior Application Manager (Sam)
  * Job Executor Application Manager (Jeeves)
  * Worker Node (Wooster)

Sam is an ApplicationMaster, which asks a ResourceScheduler from time to time about a cluster capabilities (or, if it is impossible, has a cache of pre-allocated nodes). If a cluster is not busy enough, Sam asks [MetaScheduler](https://github.com/anaderi/openlab_ship_proto/wiki/architecture-overview) for a new tasks.
After Sam receives a new task, it starts another ApplicationMaster, Jeeves, and passes him a JobDescription he got from [MetaScheduler](https://github.com/anaderi/openlab_ship_proto/wiki/architecture-overview). He returns a Jeeves AppID back (another approach when MetaScheduler sends some TaskID to Sam, and Sam has a mapping for that TaskID to Jeeve's AppID).

Sam is started by some magic :) I think that there will be a plugin for starting Senior Application Managers in each of DataCenters, which supports YARN-executors.

### Useful links
[Spark on YARN](http://blog.cloudera.com/blog/2014/05/apache-spark-resource-management-and-yarn-app-models/)