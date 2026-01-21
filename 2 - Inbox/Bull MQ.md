---
noteID: ef3ff91e-4cb7-43b1-aad3-aa4f577e643e
---




## Workers

#### **Concurrency**
- **Local concurrency Factor**
	- The local concurrency factor is a worker option that determines how many jobs are allowed to be processed concurrently (or in parallel if using sandboxed processors) for that instance.
	- **Note** that the concurrency is only possible when workers perform asynchronous operations such as a call to a database or a external HTTP service, as this is how node supports concurrency natively
	- If workers are very CPU intensive then better use **sandboxed processes**
	
- **Multiple workers**
	- workers running in different nodes
	- 
	
You can still (and it is a perfectly good practice to) choose a high concurrency factor for every worker, so that the resources of every machine where the worker is running are used more efficiently.


#### **Graceful shutdown**
```javascript
await worker.close()

```

#### **Stalled Jobs**
- when job reaches worker and starts to be processed, BullMQ places a **lock** on the job to protect it from being modified by any other client or worker.
- if CPU is very busy (due to the process being CPU intensive), the worker might not have time to renew the lock and tell the queue that it is still working on the job, which is likely to result in the job being marked as `stalled`
- A stalled job is moved back to the waiting status and will be processed again by another worker,
- If it has reached its `maximum number of stalls`, it will be moved to *failed* set

#### Sandboxed processors
- when worker performs cpu intensive tasks, it inevitably keeps the NodeJS event loop busy,
- It prevents BullMQ from doing bookkeeping such as extending job locks, ultimately leading to `stalled` jobs.
- `Sandboxed workers` run the process in a different process than the bookkeeping code. 
	- This prevents jobs from getting stalled as easily as standard workers

```javascript
// -------------- define the processor in one file
// filename : my_processor.js

import { SandboxedJob } from 'bullmq';

module.exports = async (job: SandboxedJob) => {
    // Do something with job
};


///--------------  Create worker in different file

import { Worker } from 'bullmq'

const processorFile = path.join(__dirname, 'my_procesor.js');
worker = new Worker(queueName, processorFile);



```
