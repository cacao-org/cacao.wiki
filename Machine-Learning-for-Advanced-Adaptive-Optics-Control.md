# Conventional AO control

Conventional AO control is **linear** and relies on **pre-calibration**.

## Linearity

In conventional adaptive optics (AO) control, most of the processing steps are linear. For example, input wavefront sensor (WFS) measurements are multiplied by a control matrix to yield wavefront mode coefficients, which are in turn multiplied by another matrix to yield deformable mirror (DM) commands.

## Pre-Calibration

Conventional AO systems require a response matrix (RM), also referred to as a interaction matrix, to be acquired prior to running the control loop. The RM is acquired or computed as part of the system calibration, and is then used to compute the control matrix (CM) linking input WFS measurements to output commands.


***

While much of cacao is built around this conventional AO control framework, 


# Predictive Control and Self-Calibration

