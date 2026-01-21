---
noteID: 432c4a19-7d1f-4e87-8a0a-7e9d0b565042
---
### Data Types
**Core data types**
- String
- List
- Hash
- Set
- Sorted Set

# go-redis

```go

	client := redis.NewClient(opts)

// redis.NewClient returns a client handle ( redis.Client ) for a redis server

```

-  `redis.NewClient` returns a client handle ( `redis.Client` ) for a redis server
-  this does not establish the connection
- Its good idea to use `Ping` to ensure if connection is successful


## String and hash data types

### String
- Default max size of string value : 512mb
- 
**Common string operations**
- Set
- Apply TTL (Time to Live)
- Incr, IncrBy :
	- Both are **atomic** operation
- SetArgs
- GetRange 
```go
func StringExamples(client *redis.Client, ctx *context.Context) {
	// Set
	client.Set(*ctx, "string_set", "example-value", 0)

	string_set, _ := client.Get(*ctx, "string_set").Result()
	fmt.Println("string_set : ", string_set)

	// Time to live
	client.Set(*ctx, "string_ttl", "string_ttl", 2*time.Second)
	// time.Sleep(3 * time.Second)
	string_ttl, err := client.Get(*ctx, "string_ttl").Result()
	if err != nil {
		fmt.Println("Error getting value of string_ttl")
	} else {
		fmt.Println("string_ttl : ", string_ttl)
	}

	// Incr and IncrBy
	client.Incr(*ctx, "incr_key")
	client.IncrBy(*ctx, "incr_key", 8)

	incr_key, err := client.Get(*ctx, "incr_key").Result()
	if err != nil {
		fmt.Println(err)
	} else {
		fmt.Println("incr_key: ", incr_key)
	}

	// SetArgs
	set_args, err := client.SetArgs(*ctx, "incr_key", 0, redis.SetArgs{Get: true}).Result()
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println("set_args: ", set_args)
	aftr_setargs, err := client.Get(*ctx, "incr_key").Result()
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println("aftr_setargs : ", aftr_setargs)

	// GetRange
	get_range, err := client.GetRange(*ctx, "string_set", 0, 4).Result()
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println("get_range : ", get_range)
}

```

### Common hash operation
- HSet
- HGet
- HMGet
- HGetAll
- HDel
```go
func HashExample(client *redis.Client, ctx *context.Context) {
	client.HSet(*ctx, "hash:1", "name", "John wick", "profession", "assacination")
	client.HSet(*ctx, "hash:2", []string{"name", "Naruto", "profession", "ninja"})
	client.HSet(*ctx, "hash:3", map[string]string{"name": "Tanjero", "profession": "Demon Slayer"})

	// returns only a string
	name_1, _ := client.HGet(*ctx, "hash:1", "name").Result()
	// returns array of string
	hash_2, _ := client.HMGet(*ctx, "hash:1", "name", "profession").Result()
	// return map[string]string
	hash_3, _ := client.HGetAll(*ctx, "hash:3").Result()

	fmt.Println(name_1)
	fmt.Println(hash_2)
	fmt.Println(hash_3)

	// Scan
	var user User
	client.HGetAll(*ctx, "hash:3").Scan(&user)
	fmt.Println(user.Name)
	fmt.Println(user.Profession)

	// get all keys
	hkeys, _ := client.HKeys(*ctx, "hash:1").Result()
	fmt.Println("hkeys : ", hkeys)
}

```



# Messaging with Redis
### 1. List

- Collection of items that supports operations such as `add`,`search`,`delete`
- can be used as Pub/Sub for async job processing
- Items can be sent to list by producers and received by multiple consumers in load-balanced way.
- Use cases ; 
	- background job processing
- Pros : 
	- Easy to use
	- Offers reliable API
- Cons:
	- complex use cases are not supported
- Implementation : 
	- `LPush` OR `RPush` is used to push object to the list. It acts as producer
	- `BRPop` OR `BLPop` is used to pop object from the list. It acts as consumer
- Operations 
	- LPush, RPush
	- LLen
	- LRange
	- LPop
	- LTrim
- Blocking list operations
	- BRPop
	- BLPop
```go
// ------ Producer
client.LPush(context.Background(),"list_name","val1")

// ------ Consumer
client.RPop(context.Background(),5*time.Second,"list_name")
// the above code waits for 5 seconds if there is nothing in the list. If within 5 seconds something is added to the list then it is consumed else error occurs

client.RPop(context.Background(),0,"list_name")
// waits indefinitely until something is pushed to the list. Once something is added to the queue it is poped



```


### 2. Pub/Sub

### 3. Redis streams
- Combines the features of list and pub/sub
- Core design is based on append-only log data structure
- Methods
	- XAdd -> producers can add record to streams
	- XRead -> consumers consumes from the stresm
	- XRange
	- XRevRange
	- XReadGroup -> group of consumers can distribute the processing load 
	- XPending -> monitor the state of stream
	- XDel
	- XLen


# Core redis features
### Redis pipeline
- In normal connection we have to wait for the commands to execute and return result. This takes a network round trip for request and response. When executing multiple commands this network round-trip can be a bottleneck for performance.
- In redis-pipeline based connection we can send multiple commands in a single request. 
```go

// defining the pipeline
pipe := redis.Pipeline()

// batching the commands that needs to be executed
pipe.Set(Context.Background(),key,value,5*time.Second)
pipe.Set(Context.Background(),key,value,5*time.Second)
pipe.Set(Context.Background(),key,value,5*time.Second)
pipe.Set(Context.Background(),key,value,5*time.Second)

//executing the commands
_,err := pipe.Exec(Context.Background())

```