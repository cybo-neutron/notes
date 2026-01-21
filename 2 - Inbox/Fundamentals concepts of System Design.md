---
noteID: 46c9a53d-f480-4cf8-9e63-67c62a6f1aa0
---
	#systemdesign 

## Back of the envelope calculations
- Used to find out
	- No. of TCP connections a server can support
	- No. of RPS a web server, database server, cache server etc. can handle
	- storage requirement of a service
- Types of data center servers
	- Web server
		- first point of contact after LBs
		- Mostly serve static content
		- Handle API calls from client
	- Application server
		- Runs core application and business logic
		- Provide dynamic content
		- Requires extensive computational and storage resources
	- Storage server
		- Blob storage
		- Temporary processing queue storage
		- Bigtable
		- Relational database management system (RDBMS)
		- other NoSQL systems
	- There are other data stores other than these also
		- servers for configuration management
		- monitoring
		- load balancing
		- analytics 
		- caching 
		- etc.......
	- Important latencies
	- ![[Pasted image 20251025113031.png]]
	- 




### CAP theorem
- When there is a network partition the system can either prioritize availability or consistency.
- Partition tolerance is non negotiable as we need our system/application to work even if there is network partition
- What the fuck is network partition?
	- In distributed system we keep replica of our data. And these replica data are served by different nodes. This is done so that no one server is overwhelmed by the requests coming to it.
	- These nodes talk to each other when updating or reading data.
	- Network partition refers to the fact that the connection between these nodes can be partially down.
- So in case of n/w partition we have 2 options
	- Prioritize Availability 
		- Clients should be able to perform write operations.
		- But since there is network partition the new data cannot be propagated to all the nodes.
		- So this means the read operations will be inconsistent until the network partition is recovered.
		- Eventually the data will be consistent after the network partition is recovered and all the changes are propagated to all the nodes or `quorum` of nodes.
		- conflict resolution is done when propagating the changes to all the nodes. 
			- latest write
			- application logic
			- etc.
		- eg. Facebook timeline, shopping cart, 

### PACELC theorem
"What choices does a distributed system have when there are no network partitions?"
PAC -> CAP theorm
ELC -> 

![[Pasted image 20250811232203.png]]


Examples
- PC/EC system : Bigtables and HBase. They choose consistency giving up availability over lower latency. 
- PA/EL system : Dynamo and Cassandra. Availability over consistency when partition occurs
- PA/EC system : MongoDB. 





#### Consistency Models
- In CAP theorem consistency means every successful read request will return the most recent version of data.
- But this is oversimplification as there are many different forms of consistency
- The consistency model defines the set of execution history that are valid in a system
- There are many consistency models but here are a few
	- Linearizability
	- Sequential consistency
	- Casual Consisitency
	- Eventual consisitency
- When we prioritize consistency in CAP theorem (PC system) -> we are talking about linearizability. 
- When we prioritize availabilty in CAP theorem (PA system) -> we go with eventual consistency. 


#### Isolation levels and anomalies
- **Isolation Levels**
	- Serializabilty  : 2 transaction when executed concurrently, should give the same result as thought they were executed sequentially
	- Repeatable reads : data once read during a transaction will not changes throughout the transaction
	- Snapshot isolation : 
	- Read committed : does not allow transactions to read uncommited data
	- Read uncommitted : lowest isolation level. allows transactions to read uncommited data by other transactions.


- stronger isolation levels prevent more anomalies at the cost of performance

- **Anomalies**
	- Dirty writes 
		- transaction overwrites a value that was previously written by another transaction which has not been commited yet.
		- rolling back to previous state is not possible in this case.
	- Dirty read
		- transaction reads a value changed by another transaction that has not been commited yet.
	- Fuzzy/ non-repeatable read
		- occurs when a value is retrieved twice during a transaction (without it being in the same transaction) and the value is different.
		- eg. 
			- Operation 1  read the data and commits
			- Operation 2 changes the data and commits
			- Operation 1 tries to use that data to do some operation which uses the same data that operation 2 transaction commited. Now there will be a mismatch in the data  
	- Phantom read 
		- one transaction does predicate-based read and another transaction writes/removes the data used by 1st transaction(but the first transaction is not yet commited) 
		- If this happens then 1st transaction might act upon stale/inconsitent data.
	- Lost update
		- two transaction read the same value and update it to 2 different values.
		- 1 of the 2 updates survives.
		- process executing the other update is not informed that its update was not accounted. 
	- Read skew
		- 
	- Write skew


- **Prevention of these anomalies**
	- Serializavle isolation level can prevent all these anomalies

![[Pasted image 20250908195358.png]]



## Distributed Transactions
- **Transaction**
	- A unit of work performed in a DB system. 
	- represents a change potentially composed of multiple operations.
	- Guarantees provided by distributed transactions
		- Atomicity
		- Consistency
		- Isolation
		- Durability
- **Distributed Transaction**
	- transaction takes place in 2 or more nodes
	- 2 variants of distributed transactions
		- same piece of data needs to be updated in multiple replicas
		- different data in different nodes need to be updated atomically.
			- eg. transaction in banking system. info of customer1 resides in node1 and info of customer2 resides in node2. sending and receiving money needs to be done in a single transaction but has to be handled in different nodes.
	- 

### Achieving Serializability
- A system that provides serializability guarantees that the result of any allowed execution of transactions is same as that produced by some serial execution of the same transactions.
- Types of serializability
	- **View serializability** : 
	- **Conflict serializability**
		- 2 operations are conflicting if : 
			- they belong to different transactions
			- they operate on the same data item
			- atleast one of them is a write operation
		- this results in 3 different forms of conflict
			- read-write conflict
			- write-read conflict
			- write-write conflict
		- Precedence graph
			- directed graph
			- nodes represent transactions
			- edges represents conflict b/w these operations
			- helps detect conflict
			- if it is acyclic, the schedule is conflict serializable
		- Generating a schedule that is serializable
			- Prevent transaction from making progress when there is a risk of introducing a conflict that can create a cycle.
			- Let transactions execute all their operations and check if committing that transaction will create cycle. If it does then abandon that transaction and restart from scratch.
		- These 2 approaches leads to 2 mechanisms for concurrency control
			- **Pessimistic concurrency control** 
				- blocks a transactions if it's expected to cause violation of serializability, and resumes it when it is safe to do so.
				- named pessimistic coz it is assumed that majority of transactions are expected to conflict with each other.
				- **Cons**
					- overhead of locking mechanism
			- **Optimistic concurrency control**
				- delays the check of whether committing a transaction will violate serializability.
				- transaction is aborted if commit will cause violation and is restarted and re-executed from the begining.
				- **cons**
					- wasted computation from aborted transaction.
- **Pessimistic Concurrency Control**
	- 2 phase locking (2PL)
		- protocol that uses locks to prevent concurrent transactions from interfering.
	- Types of locks
		- **Read (shared ) locks**
			- locks acquired when a record is read.
			- does NOT block read from another transaction. which is why it is called shared lock as it is being shared among multiple read locks
			- blocks write from another transaction.
		- **Write (exclusive) locks**
			- locks acquired when record is being written (insert/update/delete)
			- blocks both read and write from another transactions.
	- 2 phases of this protocol
		- Expanding phase
			- In this phase, a transaction is allowed to only acquire locks but not release any locks.
		- Shrinking phase
			- In this phase, a transaction is allowed to only release locks, but not acquire any locks.
	- **Deadlocks**
		- the locking mechanism introduces the risk for deadlocks.
		- ways to deal with deadlocks
			- Prevention 
				- At the application level acquire all the locks required during the transaction in advance in an ordered way.
			- Detections
				- detects deadlock and break them.

```
	t1 ------- holds -------------> resource A
	|                                    △ 
	|                                    |
   needs                               needs      
	|                                    |
	▿                                    |
	resource B <------holds------------ t2
```


- **Optimistic Concurrency Control**
	- transactions can access data items without acquiring locks on them.
	- executes in 3 phases
		- Begin
		- Read and modify
		- Validate and commit/rollback
	- Ways to implement validation logic
		- Version checking 
			- compare version number of data items
		- Timestamp ordering
			- checks if any later transaction wrote data this transaction read, which would cause an abort.
		- 

