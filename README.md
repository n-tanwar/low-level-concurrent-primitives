# low-level-concurrent-primitives
Lock-free single-producer single-consumer circular queues (C++11) and multi-threaded state concurrent processors (Java). Implements explicit alignas(64) hardware cache-line isolation to eliminate L1/L2 cache false sharing under high contention. Audited by IIT-B Systems Architect &amp; BITS Pilani CS Core.
