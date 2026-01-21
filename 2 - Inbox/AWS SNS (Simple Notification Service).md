---
noteID: 58878838-b8b2-4432-b723-c448c7318203
---
#aws #backend 

- send and receive notifications
- Pub/Sub model
	- messages can be **published** to a **topic** and sent to all subscribers

- subscribers supporting SNS -> 
	- Amazon SQS
	- AWS Lambda
	- Mobile push notification
	- email
	- ...
- Two types of topic
	- Standard
		- order of message is NOT maintained
		- duplication possible
	- FIFO
		- order of message is  maintained
		- duplication NOT possible
- Any message published to any topic can be replicated and sent to multiple subscriber endpoints
	- this is known as **fanout**
	- allows  parallel asynchronous processing
	- message can be filtered and specific types of messages can be published to specific subscriber endpoints



CRON expressions
- An `*` (asterisk) is used to include all values available for a field.
- A `,` (comma) is used to include additional fields. For example, we can write MON, TUE, WED in the day of the week field.
- A `-` (dash) is used to include ranges. For example, we can provide 1–4 in the month field to include the first four months in our CRON expression.
- A `?` (question mark) is used to include don’t care values.
	
```
|**Schedule Time**|**CRON Expression**|
|---|---|
|27th December, 2023. AT 5:00 PM|cron(0 17 27 DEC ? 2023)|
|Every 30 minutes on every Sunday|cron(30 * ? * SUN *)|
|Every Monday to Friday, At 8:30 PM|cron(30 20 ? * MON-FRI *)|
```


To invoke a function at a constant rate, we can provide a rate expression with the syntax, `rate(value unit)`.
Unit : 
	- minute/minutes
	- hour/hours
	- day/days
