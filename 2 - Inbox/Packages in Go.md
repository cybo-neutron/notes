---
noteID: 7e895eb4-4c74-4de9-a675-b49c514e449f
---
#golang 
### Locking and `sync` package
**Race condition**  : 
```
sync.Mutex
sync.Mutex.Lock()
sync.Mutex.Unlock()

sync.RwMutex
sync.RwMutex.Lock()   ----> same as normal Mutex lock
sync.RwMutex.RLock()  ----> many readers but locked for writing 


once.Do(call)
```