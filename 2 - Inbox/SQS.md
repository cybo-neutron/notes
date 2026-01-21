---
noteID: ba49c47f-4801-4ba1-a125-a083b616865f
---
Queues
- Standard
	- unordered
	- msg sent atleast once
- FIFO
	- ordered
	- msg sent exactly once

Attributes related to SQS
- Visibility timeout
	- sqs doesn't delete msg automatically 
	- you have to delete msgs manually
	- when a consumer consumes msg, sqs sets a visual timeout for that msg so that other consumers can't process it
	- We must make sure that out application processes the message within this time period. ( Or else it might be processed twice)
	
	- default : 30 s
	- min : 0s
	- max : 12 hrs
- Message retention period
	- after this period expires, all messages from sqs is deleted
	- default : 4days
	- max 14 days
- Delivery Delay
	- delay before msgs sent to consumers
	- default 0s
	- max 15 min
	-  
- Max msg size
	- 256 kb
	- 
- Receive msg wait time
	- max time queue waits for msg once it receives request
	- if value > 0 , the queue allows long-polling

https://sqs.us-east-1.amazonaws.com/243597615376/MyQueue

Short polling vs Long polling
- Short polling
	- immediate response is sent to all requests to fetch msg from the queue
	- empty response is sent in case there is no msg
	- `Receive message wait time = 0 ` 
- Long Polling
	- sqs waits for a specific time before sending response in case queue is empty
	-  `Recieve message wait time != 0`

#### Dead letter queue
- msgs sent to this queue in case some error occurs
- We can specify the `receive count` associated with a message. If this exceeds then send to DLQ
- Alarms can also be created when msgs are pushed to dlq
- 