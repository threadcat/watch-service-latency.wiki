#### Brief summary
Initial idea to find out WatchService latency turned around to utility set comparing interprocess communications.

| Media            | Latency, µs |
|------------------|-------:|
| WatchService     | 14.680 |
| Sockets          |  9.371 |
| FileChannel      |  1.962 |
| MappedByteBuffer |  0.071 |

#### Notes
* GC parameters in scripts are not to optimize it but to avoid it. GC overshadows actual time if wakes up.
* The goal was to get timing for analysis not writing zero-gc code.
* Time granularity ~22 ns.
* Using file 'append' instead of 'update' would make FileChannel slower ~1-5%.
* /tmp (tmpfs) has a reduced volume of disk I/O so getting numbers for a particular system it is needed to replace parameter '/tmp' with working folder.

| Interface     | File update latency, µs |
|---------------|------:|
| SATA3         | 1.301 |
| NVMe          | 1.059 |
| tmpfs (SATA3) | 0.793 |

#### Considerations
* WatchService combines events when frequency is high enough.
