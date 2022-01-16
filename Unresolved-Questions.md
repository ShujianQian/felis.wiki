# Questions 
## Does a barrier exist between the end of execution and major GC? [Link](https://github.com/ShujianQian/felis/wiki/2.-Batched-Transactions#major-gc)
## How does the counter for the barrier work? [Link](https://github.com/ShujianQian/felis/wiki/2.-Batched-Transactions#barrier-implementation-between-phases)
## Why can a vhandle be appended to a per core garbage queue during the execute phase? [Link](https://github.com/ShujianQian/felis/wiki/2.-Batched-Transactions/#implementationwalkthrough) 
## Is it possible for a vhandle to be within the per core garbage queue in multiple slots for k epochs? If so, does that break the promise of performing GC every k epochs since the last update? Does it matter?

## Why does vhandle prepareInsert add a new version during this phase? [Link](https://github.com/ShujianQian/felis/wiki/2.-Batched-Transactions#prepareinsert-insert-phase)