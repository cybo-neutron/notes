---
noteID: 9a365d5f-2dcd-46fe-b5ed-22daae1912f1
---
## Consensus Problem
- Different nodes in a distributed system try to reach an agreement on a specific thing
	- In case of distributed transaction, whether a transaction has been commited or not.
	- In case of message delivery, whether a message has been delivered or not.
- *Consensus* is the problem of making all the nodes agree on a single value `v`.
- Following properties must also be satisfied
	- Termination : Every non-faulty nodes must eventually decide
	- Agreement : Every non-faulty nodes must agree on the same value
	- Validity : The agreed value must have been suggested by one of the nodes.
- Use cases of consensus
	- Leader election
	- Distributed locking
	- Atomic broadcast.


### FLP impossibility theory
-  If processes can fail and there’s no timing guarantee on communication, you can’t be sure that all processes will eventually agree (reach consensus).
- So FLP isn’t saying consensus is _impossible_—just that in a purely asynchronous model with failures, you can’t have a deterministic algorithm that _always_ works.
- 

