## Running AO control loop, mixed CPU/GPU

In this test, we rely on GPUs to perform the compute intensive steps.

Test case: 
- 14,400 sensors, 2000 actuators, 3 kHz loop.
- sensor mask reduces number of sensors to 6827 active pixels
- DM mask reduces number of actuators to 1833 active actuators
- Number of modes = 1089
- GPU#1 performs MVM from sensors to modes:  [6827 x 1089] x [6827] -> [1089]  
- GPU#2 performs MVM from modes to actuators: [1089 x 1833] x [1089] -> [1833]

GPU#1 utilization

    RTX2080Ti    43%
    GTX1080Ti    65%
    GTX980Ti     72%

GPU#2 utilization

    RTX2080Ti     9%
    GTX1080Ti    12%
    GTX980Ti     15%







