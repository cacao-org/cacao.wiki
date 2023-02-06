
Modal Control


***

# 1. Overview

In modal control, the AO loop computation is split in 3 sequential steps:

- **WFS modal extraction**: WFS mode coefficients are computed (input: WFS signal, output: WFS mode coefficients)
- **modal filtering**: is applied (input: WFS mode coeffiticents, output: DM mode coefficients)
- **DM modal expansion**: DM mode coefficients are applied to DM (input: DM mode coefficients, output: DM control shape)

For example, if the WFS signal is a 2D image of 100x100 pixel, the DM is a 2D array of actuators of 50x50 actuators, and the modal control operates on 200 modes, the following compuations will be performed:

- **WFS modal extraction**: Matrix-Vector-Multiply (MVM):
	- WFS modes matrix **CMmodesWFS** (100x100)x200
	- Input WFS signal vector **WFSim** 100x100
	- Output WFS mode values: **modevalWFS** 200
	- Computation : CMmodesWFS x WFSim -> modevalWFS
- **modal filtering**: For each mode, run a leaky integrator:
	- Input WFS mode values **modevalWFS**: 200
	- Output WFS mode values **modevalDM**: 200
	- Computation: modevalDM(t) = (modevalDM(t-1) - gain x modevalWFS(t)) x (1-leak) 
- **DM modal expansion**:
	- DM modes matrix **CMmodesDM**: (50x50)x200
	- Input WFS mode values **modevalDM**: 200
	- Output DM control map **dmC**: 50x50
	- Computation: modevalDM x CMmodesDM -> dmC

More advanced control schemes (predictive control etc..) may be included in the modal filtering.



# 2. Control Modes

The control modes are represented in both WFS space (**CMmodesWFS**) and DM space (**CMmodesDM**).

