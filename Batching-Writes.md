# Batch Persistence

One of our primary goals is to have useable data in the database.  We therefore want to make sure that our error rate is not too high before considering a days worth of writes for a region as _valid_.  Every write is therefore batched, and when the region is complete we check its total successes and failures before committing to a write.

## Batching individual tasks

We write an object called `BatchMessage` to the regions pubsub topic whether a task fails or passes.

### The BatchMessage object

The fields in BatchMessage are:

1. [Task](https://github.com/Recidiviz/recidiviz-data/blob/master/recidiviz/ingest/scrape/task_params.py)
2. [IngestInfo](https://github.com/Recidiviz/recidiviz-data/blob/master/recidiviz/ingest/models/ingest_info.py)
3. error - an error message if it exists
4. trace_id - the trace id so the task can be found if need be

### Writing errors

If the task failed, the failure is caught and a BatchMessage is published with the `task`, `error`, and `trace_id`.  Note that if a task fails, it still returns a `500` error and retries some number of times.  Each retry incurs a failed write to the pubsub and these are deduped using the task.

### Writing Successes

If the task passes, the BatchMessage is published with the `task`, and `ingest_info`.  Note that we still publish the task because pubsub does not guarantee that a message is sent only once so this is used to dedupe the successes as well.

## Writing to the database

Once the scraper is complete and all tasks are published, the batch_persistence endpoint is hit indicating which region should be written.  The batch_persistence flow goes through the following steps:

1. Read all messages from pubsub
1. For every message, check if we have already seen a success from that task, if so we discard it because if a task has a success we can ignore failures (a task can fail twice and pass the third time for example).  This also protects against multiple successful messages being sent by pubsub.
1. From these messages we build a proto to write, and only write if a sufficient number of tasks passed
1. Similarly, the persistence layer counts errors on each of the individual people and fails the write if too many failed.

### Multi-threaded pulls from pubsub

Pubsub has trouble reading all messages off of a topic in a timely fashion, the method we use is to spawn 5 threads that all pull from the topic at the same time and return.  We continuously spawn 5 threads and keep reading and we stop if and only if all 5 threads returned no messages.  