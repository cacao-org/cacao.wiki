## OS setup

cacao runs under linux.

Consider the following kernel options

- Disable Indirect Branch Restricted Speculation (ibrs)
- Disable Indirect Branch Prediction Barriers (ibpb)
- Disable Page Table Isolation (pti)
- Disable L1 Cache Flushing (l1tf)
- Disable Microarchitectural Data Sampling (mds)

Notes and links:
- [Mitigating the Performance Impact of Meltdown/Spectre Kernel Patches](https://www.wayoflinux.com/blog/meltdown-spectre-performance)
- [L1 cache flushing](https://wiki.ubuntu.com/SecurityTeam/KnowledgeBase/L1TF)
- [Microarchitectural Data Sampling](https://wiki.ubuntu.com/SecurityTeam/KnowledgeBase/MDS)


Some of the settings can be done at runtime. For example:

    echo 0 > /sys/kernel/debug/x86/ibrs_enabled







Full recommended list:

    noibrs noibpb nopti nospectre_v2 nospectre_v1 l1tf=off nospec_store_bypass_disable no_stf_barrier mds=off mitigations=off 



~~~
        mitigations=
                        [X86,PPC,S390,ARM64] Control optional mitigations for
                        CPU vulnerabilities.  This is a set of curated,
                        arch-independent options, each of which is an
                        aggregation of existing arch-specific options.

                        off
                                Disable all optional CPU mitigations.  This
                                improves system performance, but it may also
                                expose users to several CPU vulnerabilities.
                                Equivalent to: nopti [X86,PPC]
                                               kpti=0 [ARM64]
                                               nospectre_v1 [PPC]
                                               nobp=0 [S390]
                                               nospectre_v2 [X86,PPC,S390,ARM64]
                                               spectre_v2_user=off [X86]
                                               spec_store_bypass_disable=off [X86,PPC]
                                               ssbd=force-off [ARM64]
                                               l1tf=off [X86]

        nohalt          [IA-64] Tells the kernel not to use the power saving
                        function PAL_HALT_LIGHT when idle. This increases
                        power-consumption. On the positive side, it reduces
                        interrupt wake-up latency, which may improve performance
                        in certain environments such as networked servers or

        pcie_bus_perf   Set device MPS to the largest allowable MPS
                                based on its parent bus. Also set MRRS (Max
                                Read Request Size) to the largest supported
                                value (no larger than the MPS that the device
                                or bus can support) for best performance.

        schedstats=     [KNL,X86] Enable or disable scheduled statistics.
                        Allowed values are enable and disable. This feature
                        incurs a small amount of overhead in the scheduler
                        but is useful for debugging and performance tuning.

        workqueue.power_efficient
                        Per-cpu workqueues are generally preferred because
                        they show better performance thanks to cache
                        locality; unfortunately, per-cpu workqueues tend to
                        be more power hungry than unbound workqueues.

                        Enabling this makes the per-cpu workqueues which
                        were observed to contribute significantly to power
                        consumption unbound, leading to measurably lower
                        power usage at the cost of small performance
                        overhead.

                        The default value of this parameter is determined by
                        the config option CONFIG_WQ_POWER_EFFICIENT_DEFAULT.
~~~



## Runtime system configuration script

cacao provides a generic [config script](https://github.com/cacao-org/AOloopControl/blob/master/scripts/aocscripts/SystemConfig_generic) to setup a computer for high performance real-time operation. The script will need to be edited to match your system configuration and contains notes to help you do so. Please read notes and adapt script before running it. 


