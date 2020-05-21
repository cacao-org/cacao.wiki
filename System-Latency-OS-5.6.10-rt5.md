# Tools

Latency tests use rt-tests' cyclictest to deploy as many threads as there are cores. Stress tests (heavy load) use stress-ng.
Test script is in bin directory:

    runtestrt XXXX Y
    # XXXX: test index. Output fies will containt this index
    # Y stress mode. 0: no stress. 1: stress

Note that this is an extreme test case where all cores are occupied and there is no "idle" compute resource where pthreads can go. Typical performance for a cacao setup should be significanty better.
Those tests allow to see very well when a core actually got an significant interrupt (trailing humps in the curves)




# Kernel 5.6.10-rt5 PREEMPT RT

    uname -a
    Linux scexaortc 5.6.10-rt5 #1 SMP PREEMPT_RT Tue May 19 07:53:57 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux

Note: cpupower does not install on custom kernel.
Using following script to change to/from "performance"

```
echo "$1" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

Turn gdm / lightdm off for these tests (not done, but no user was logged graphically)

All 3 min tests - 5 kHz (900000 iterations)

### No load - performance
![alt text](latencyfigs/latencyplot.0020.0.png "Latency")

### Heavy load - performance
![alt text](latencyfigs/latencyplot.0020.1.png "Latency")


### No load - performance + setlatency 0 
![alt text](latencyfigs/latencyplot.0023.0.png "Latency")

### Heavy load - performance + setlatency 0
![alt text](latencyfigs/latencyplot.0023.1.png "Latency")




## 30 loading threads (instead of 36), but no core affinity
The stressing threads tend to hop around the cores, but give us an averaging of the latency. This is far from optimal due to the scheduler-induced latency.

### No load - performance - setlatency 0
![alt text](latencyfigs/latencyplot.0021.0.png "Latency")

### Heavy load - performance - setlatency 0
![alt text](latencyfigs/latencyplot.0021.1.png "Latency")

### No load - performance - setlatency 0 - no memory locking
![alt text](latencyfigs/latencyplot.0022.0.png "Latency")

### Heavy load - performance - setlatency 0 -  no memory locking
![alt text](latencyfigs/latencyplot.0022.1.png "Latency")

## Locked core affinities on 20 cores and dedicated cpusets (AOloop SystemConfig script)

This is a more relevant configuration to the effective execution of the AO loop: 20 single process shielded cores (AO real-time), and 16 free cores (offline computation and user-side). We can easily spot the differences between those pack of 20 and 16.

### No load - performance - setlatency 0 - no memory locking
![alt text](latencyfigs/latencyplot.0024.0.png "Latency")

### Heavy load - performance - setlatency 0 -  no memory locking
![alt text](latencyfigs/latencyplot.0024.1.png "Latency")
