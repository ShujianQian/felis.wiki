- The original YCSB is a key-value store benchmark [4] that does not
specify transactions. In our evaluation, we group 10 unique
key accesses (either read or write) in a single transaction.
We use a total of 10M keys, and each row is 1000 bytes.
- Main functions goes to yscb_workload.cc
- some ycsb conf
```
    if (Options::kYcsbContentionKey) {
      ycsb::Client::g_contention_key = Options::kYcsbContentionKey.ToInt();
    }
    if (Options::kYcsbSkewFactor) {
      ycsb::Client::g_theta = 0.01 * Options::kYcsbSkewFactor.ToInt();
    }
    if (Options::kYcsbReadOnly)
      ycsb::Client::g_extra_read = Options::kYcsbReadOnly.ToInt();

    ycsb::Client::g_dependency = Options::kYcsbDependency;
```
- start one loader and one ycsb client

