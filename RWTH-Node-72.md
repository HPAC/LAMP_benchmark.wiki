# Experiment Node

## Details
The experiments were run on node `linuxihdc072` on the RWTH Compute Cluster.

* CPU: 2 x Intel(R) Xeon(R) CPU E5-2680 v3 @ 2.50GHz
  * L1d cache:             32K
  * L1i cache:             32K
  * L2 cache:              256K
  * L3 cache:              30720K
  * NUMA node0 CPU(s):     0,2,4,6,8,10,12,14,16,18,20,22,24,26,28,30,32,34,36,38,40,42,44,46
  * NUMA node1 CPU(s):     1,3,5,7,9,11,13,15,17,19,21,23,25,27,29,31,33,35,37,39,41,43,45,47
* Mem: 62G
* Intel(R) Turbo Boost: Disabled

## NUMA regions

`numactl --hardware` returns:
```
available: 2 nodes (0-1)
node 0 cpus: 0 2 4 6 8 10 12 14 16 18 20 22 24 26 28 30 32 34 36 38 40 42 44 46
node 0 size: 32546 MB
node 0 free: 31011 MB
node 1 cpus: 1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47
node 1 size: 32768 MB
node 1 free: 31218 MB
node distances:
node   0   1 
  0:  10  21 
  1:  21  10 
```