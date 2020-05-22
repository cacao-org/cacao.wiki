# Tools

Latency tests use rt-tests' cyclictest to deploy as many threads as there are cores. Stress tests (heavy load) use stress-ng.
Test script is in bin directory

    $ runtestrt XXXX Y
    # XXXX: test index. Output files will containt this index
    # Y stress mode. 0: no stress. 1: stress

Those tests allow to see very well when a core actually got an significant interrupt (trailing humps in the curves)


# Kernel 5.6.10-rt5 PREEMPT RT

    $ uname -a
    Linux scexaortc 5.6.10-rt5 #1 SMP PREEMPT_RT Tue May 19 07:53:57 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux

Note: cpupower does not install on custom kernel.
Using following script to change to/from "performance"


## Initial setup for the machine

First, we build a cpu shielded set for the purpose of this testing, with 24 cores in and 8 cores left for general purpose.

    $ sudo cset shield --cpu 9-35
    $ cset set
    cset: 
             Name       CPUs-X    MEMs-X Tasks Subs Path
     ------------ ---------- - ------- - ----- ---- ----------
             root       0-35 y     0-1 y   956    2 /
             user       9-35 y       0 n     0    0 /user
           system        0-8 y       0 n   321    0 /system


We're are trying to avoid as many scexao-specific scripts for this tutorial, but many of the commands provided here are factored in the `AOloop/SystemConfig` script

```
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

echo 0,000001ff | sudo tee /proc/irq/default_smp_affinity
echo 0,000001ff | sudo tee /proc/irq/*/smp_affinity

echo 1000 | sudo tee /proc/sys/vm/stat_interval
echo 5000 | sudo tee /proc/sys/vm/dirty_writeback_centisecs

echo 0 | sudo tee /sys/devices/system/machinecheck/machinecheck*/check_interval
echo 0 | sudo tee /proc/sys/kernel/watchdog
echo 0 | sudo tee /proc/sys/kernel/nmi_watchdog

# Dangerous: don't usually do that
echo -1 | sudo tee /proc/sys/kernel/sched_rt_runtime_us
```

Note: we do not add a

    echo 0 | sudo tee /dev/cpu_dma_latency

for the tests, it is actually included in the `cyclictest` call.

## Reverting the initial setup
```
echo ondemand | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Didn't bother reverting the IRQs ...

echo 1 | sudo tee /proc/sys/vm/stat_interval
echo 500 | sudo tee /proc/sys/vm/dirty_writeback_centisecs

echo 300 | sudo tee /sys/devices/system/machinecheck/machinecheck*/check_interval
echo 1 | sudo tee /proc/sys/kernel/watchdog
echo 1 | sudo tee /proc/sys/kernel/nmi_watchdog

# Reenable the cpufreq throttling
echo 950000 > /proc/sys/kernel/sched_rt_runtime_us


```


# Test results

All tests are done over 1 minute - with cyclictest running at 5 kHz (300000 iterations), incrementally adding the system tweaks listed above.
The stressing command roughly is:

    # stress-ng --cpu $NBcores --timeout $((${DURATION} + 15))s &

adding a `--taskset` option and wrapping in a `cset shield --exec` to run in the cpu set.
The measuring command is roughly

    # cyclictest --loops=${LOOPS} -a -t $NBcores --priority=${PRIO} --interval=${INTV} -h10000 -q

Note: some cores (alternating, roughly 3-5 out of 26) don't seem to stress, sometimes for several seconds in a row... Presuming this is due to the cyclictest preempting too much !

### Vanila boot + CPU set
#### No load
![alt text](latencyfigs/latencyplot.0020.0.png "Latency")

#### Stressed
![alt text](latencyfigs/latencyplot.0020.1.png "Latency")


### Adding performance scaling governor
#### No load
![alt text](latencyfigs/latencyplot.0021.0.png "Latency")

#### Stressed
![alt text](latencyfigs/latencyplot.0021.1.png "Latency")


### Moving IRQs out of the CPU set
#### No load
![alt text](latencyfigs/latencyplot.0022.0.png "Latency")

#### Stressed
![alt text](latencyfigs/latencyplot.0022.1.png "Latency")


### Extending vm stat
#### No load
![alt text](latencyfigs/latencyplot.0023.0.png "Latency")

#### Stressed
![alt text](latencyfigs/latencyplot.0023.1.png "Latency")


### Disabling machine check and watchdogs
#### No load
![alt text](latencyfigs/latencyplot.0024.0.png "Latency")

#### Stressed
![alt text](latencyfigs/latencyplot.0024.1.png "Latency")


### As above - extended to 10 mins - this may be the canonical configuration without going all the way to disabling the throttling (which is risky).
#### No load
![alt text](latencyfigs/latencyplot.0025.0.png "Latency")

#### Stressed
![alt text](latencyfigs/latencyplot.0025.1.png "Latency")


### Disabling CPU throttling altogether
#### No load
![alt text](latencyfigs/latencyplot.0026.0.png "Latency")

#### Stressed
![alt text](latencyfigs/latencyplot.0026.1.png "Latency")


