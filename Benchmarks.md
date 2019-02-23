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



## Predictive Control: 500-modes, 16th order prediction

In this test, the loop is running at 2kHz. A new predictive filter is computed every 200,000 measurements (100 sec). The data matrix size is 5GB (400x16x200000 elements, single precision). A single GPU performs the required SVD computation. The problem size is just below the memory limit for a RTX2018Ti GPU.

    Time to accumulate new data matrix               :  100 sec
    Total predictive filter compute + update time    :   26 sec
    Timing info: 
    [setup]                                  0.054 ms
    [copy input to GPU]                   1742.331 ms
    [compute trans(A) x A]                1498.422 ms
    [setup]                                  0.024 ms
    [Compute eigenvalues]                 1896.963 ms
    [Select eigenvalues]                   702.780 ms
    [Compute M2]                            32.967 ms
    [Compute Ainv]                        1172.749 ms
    [Get Ainv from GPU]                   2189.683 ms
    [output setup]                           0.005 ms
    [Write output array]                  2119.278 ms
    [Test output]                            0.001 ms
    [Optional gemm]                        701.399 ms



