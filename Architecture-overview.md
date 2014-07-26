The system involves the following entities:
  * Client 
  * MetaScheduler
  * Executor

A Client has a necessity to compute something. He or she creates a [JobDescriptor](https://github.com/anaderi/openlab_ship_proto/wiki/Task-descriptor) and send it to MetaScheduler.

The Client can ask MetaScheduler about a task status or termination.

According to it's internal state, an Executor ask MetaScheduler for new tasks. MetaScheduler can split original [JobDescriptor](https://github.com/anaderi/openlab_ship_proto/wiki/Task-descriptor) of the Client into several pieces and return only some of them to the Executor. The Executor must provide a TaskID to MetaScheduler, so that MetaScheduler could be able to specify the task status or terminate the task.