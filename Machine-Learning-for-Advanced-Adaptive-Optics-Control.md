# Conventional AO control

Conventional AO control is **linear** and relies on **pre-calibration**.

## Linearity

In conventional adaptive optics (AO) control, most of the processing steps are linear. For example, input wavefront sensor (WFS) measurements are multiplied by a control matrix to yield wavefront mode coefficients, which are in turn multiplied by another matrix to yield deformable mirror (DM) commands.

## Pre-Calibration

Conventional AO systems require a response matrix (RM), also referred to as a interaction matrix, to be acquired prior to running the control loop. The RM is acquired or computed as part of the system calibration, and is then used to compute the control matrix (CM) linking input WFS measurements to output commands.


***

While much of cacao is built around this conventional AO control framework, more advanced control schemes should yield significant performance gains. Consequently, cacao is build to support further development in these areas. This page describes such modes and how they may be implemented. Much of this is at the early R&D stage and has not made it into the source code yet. 

cacao supports development of advanced wavefront control approach by:

- Providing real-time read/write access to all raw data and telemetry streams
- Providing real-time pseudo-open loop reconstruction
- Adopting a modular software design where additional compute processes can be deployed 


***


# On-the-fly Calibration

Pre-calibration is often inaccurate: the WFS response (RM) may depend on continuously varying atmospheric conditions, and may be very difficult to match the on-sky response with an internal light source. The most reliable way to measure the RM is to do so on-sky, while the AO loop is already running. Ideally, this can be done continuously as a non-invasive background task.

cacao supports on-the-fly calibration by use of multiple DM channels, as if the user could control multiple independent DMs. Every time one of the DM channels is modified, they are all added prior to sending the command to the physical DM. This allows AO loop control to write on one DM channel while another channel is used to measure the RM. With good timing calibration, the DM modulation required to acquire a RM can also be sent very rapidly to minimize the contribution of residual atmospheric turbulence to the RM, and so that a new RM can be quickly measured.


***

# Predictive Control 



***

# Sensor Fusion


# Real-time PSF estimation


