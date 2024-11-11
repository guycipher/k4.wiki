Running a benchmark kind stress test.  I ran the go bench program seen here https://github.com/guycipher/k4/blob/main/bench/bench.go
With the following parameters
```
go build -o bench bench.go && ./bench -num_ops 10000000 -num_threads 4 -flush_threshold (1024*1024)*512 -compaction_interval 3600
```

The results for above test on the VM show
![Screenshot from 2024-11-11 06-12-13](https://github.com/user-attachments/assets/9734c462-36b6-437f-aca2-d41a7980be85)


Compaction was not triggered in above bench as it was set to an hour.  In my further benchmarks I will do 100 or 200 million operations and set compaction to a less interval so compaction can occur at least once or twice.


I am still benchmarking RocksDB, I'm not too familiar with how I can set it similarly.  I'm going to have to read up on this bit.