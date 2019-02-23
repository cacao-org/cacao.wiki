Test system:

    Dual-socket Intel scalable 6150 running at 3GHz (turbo), RAM=315GB
    GPUs: Nvidia RTX2080Ti (x2), GTX1080Ti (x2), GTX980Ti (x4)
    kernel: 4.18.0-15-lowlatency #16-Ubuntu SMP PREEMPT
    cacao v0.1.02-dev
    nvidia driver 410.93, CUDA 10.0, MAGMA 2.5



## Running AO control loop, mixed CPU/GPU, one GPU per MVM

In this test, a single WFS drives a single DM at high speed (3kHz). Compute-intensive operations (MVMs) are deployed to GPUs (one GPU for each of the two MVMs).

Test case: 
- 14,400 WFS sensors, 2000 DM actuators, 3 kHz loop.
- sensor mask reduces number of sensors to 6827 active pixels
- DM mask reduces number of actuators to 1833 active actuators
- Number of modes = 1089
- GPU performs MVM#1 from sensors to modes:  [6827 x 1089] x [6827] -> [1089]  
- Modal control done by CPU, includes real-time pseudo-open loop reconstruction
- GPU performs MVM#2 from modes to actuators: [1089 x 1833] x [1089] -> [1833]

MVM#1 GPU utilization

    RTX2080Ti    43%
    GTX1080Ti    65%
    GTX980Ti     72%

MVM#2 GPU utilization

    RTX2080Ti     9%
    GTX1080Ti    12%
    GTX980Ti     15%

CPU utilization (intel Xeon scalable 6140)

    aolrun process (main loop)   17.5%  (per core, deployed on 6 cores)
    dmcomb process               11.4%  (single core)

The highest load is on the GPU performing MVM#1 (43% utilization).

**The max compute loop speed for this configuration would be approximately 7 kHz**, at which point MVM#1 takes 100% of a single GPU.


## Splitting MVM#1 to multiple GPUs








