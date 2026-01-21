---
noteID: 93070fa8-1f44-43c8-b8c9-e284f4cf9133
---
#golang #backend 

## References
https://victoriametrics.com/blog/go-sync-once/


## INTRODUCTION

- the basic building block for structuring concurrent programs are `goroutines` and `channels`
- `Do not communicate by sharing memory. Instead, share memory by communicating. Communication forces coordination`
- **Racing condition** 
	- different threads/processes trying to manipulate the same shared resource at the same time
	- this leads to unpredictable unexpected results 
	- **examples**
		- Dead lock
		- Livelocks
		- Priority inversion
	- ***solution*** : `synchronizing` the threads and locking the data so that 1 thread can change the data at a time.

### ***Synchronization*** 
-  `sync` package from standard library
- classical approach`thread-per-connection` is not efficient enough.
- Go adheres to a better-suited paradigm `Communicating Sequential Process`
	- also known as `message-passing model`
- 
## Goroutines
- parts of application that run concurrently are called goroutine
- mapped to one or more threads according to their availabilty
- goroutine-scheduler acomplishes this in the Go runtime
- Goroutines run in the same address space. 
	- `sync` package can be used to synchronize, but it is highly discouraged
	- **`channels` are recommended to be used in goroutines**
- Goroutines are lightweight, much lighter than threads
	- created with a 2 KB memory stack-space on the heap
	- use *segmented stack* for dynamically growing/shrinking theit memory-usage.
	- stack management is automatic.
	- the garbage collector does not manage the stacks, they are freed directly when the goroutine exits
	- stack of a goroutine grows/shrinks as needed
		- no possibility for stack overflow
	- 
- 2 styles of concurrency
	- **deterministic** : well-defined ordering
	- **non-deterministic** : locking/mutual exclusion but undefined ordering
- Goroutines and channels promote deterministic concurrency
- A running goroutine can stop itself by calling `runtime.Goexit()`
- When one goroutine is very processor intensive`runtime.Gosched()` can be run periodically in computation loops. This yields the processor allowing other goroutines to run.

##### GOMAXPROCS





```go
package main
import (
  "fmt"
  "sync"
)

func HeavyFunction1(wg *sync.WaitGroup) {
  defer wg.Done()
  // Do a lot of stuff
}

func HeavyFunction2(wg *sync.WaitGroup) {
  defer wg.Done()
  // Do a lot of stuff
}

func main() {
  wg := new(sync.WaitGroup)
  wg.Add(2)
  go HeavyFunction1(wg)
  go HeavyFunction2(wg)
  wg.Wait()
  fmt.Printf("All Finished!")
}
```

##### Goroutines vs coroutines
Coroutines is a concept in Python, Lua, C#.
Differences
- Goroutines imply parallelism, Coroutines in general do not.
- Goroutines communicate via channel, |  Coroutines communicate via yield and resume operations

## Channels

- Goroutines could communicate by using shared variables. But it is highly discouraged.
- communication through channels guarantees synchronization.
- Data is passed around on channels
	- only one goroutine has access to the data at a given point of time. 
	- channel = conveyor belt
		- 1 machine loads -> another machine unloads
- Channels server 2 purpose of communication
	- exchange value with **synchronization**
	- two calculations(goroutines) are in a known state at any time.
- **syntax**
```go
var identifier chan datatype
identifier = make(chan datatype)
// OR
identifier := make(chan datatype)

// channel of channels of int
ch_int := make(chan chan int)

// channel of functions
funcChan := make(chan func())

// --- CLOSING A CHANNEL
close(channel_name)

// ---- sending data to a channel
ch <- "hello"

// ------ receiving data from a channel
var val string
val = <- ch
//OR
val := <- ch

```



### Channel direction 
```go
var send_only chan<- int // data can only be sent (written) to the channel

var recv_only <-chan int // data can only be received (read) from the channel
```