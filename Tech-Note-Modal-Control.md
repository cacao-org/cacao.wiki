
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

The control modes are represented in both DM and WFS space :

	- **CMmodesWFS** is a 3D data cube where each slice is the mode in WFS space
	- **CMmodesDM** is a 3D data cube where each slice is the corresponding DM displacement map

Since **CMmodesWFS** is used to decompose the input WFS signal in modal coefficients, it should be an orthogonal basis (dot product between different slices is zero), such that the WFS signal can be multiplied by CMmodesWFS to yield the WFS mode values modevalWFS.

**CMmodesDM** is used to expand the DM mode values (modevalDM) into a DM shape, which does not require CMmodesDM to be an orthonormal.



# 3. Linear Response (Response Matrix)

The AO system response matrix captures the linear relationship between DM perturbations and WFS signal. In cacao, this is stored as a pair of 3D data cubes:
	
- **RMmodesDM** are the DM patterns for which the system response is measured
- **RMmodesWFS** are the corresponding WFS linear responses

For example the first two slices of the RMmodesDM cube may be tip and tilt on the DM, and the first two slices of RMmodesWFS are then the WFS linear response to tip and tilt respectively. This representation allows for a wide range of calibration to be stored, including zonal (RMmodesDM slices are then single pixel actuations), Fourier (RMmodesDM slices are sine waves on the DM), or Zernike.



# 4. Computing Control Modes from Linear Response

The control modes can be computed by principal component analysis (PCA) of the WFS responses as follows:

- Perform PCA on **RMmodesWFS**, which identifies the main components of the WFS response for the set of DM actuations (**RMmodesDM**). The result of this decomposition is **CMmodesWFS**, which by construction is an orthonormal basis that can be used to decompose the WFS signal into mode values by MVM.
- In the above step, store the linear transformation used to go grom **RModesWFS** to **CMmodesWFS**, and apply the same tranformation to **RMmodesDM** to compute **CMmodesDM**. This ensures that **CMmodesDM** is the DM-space representation of the control modes.
	
The calibration process may then consist of the following steps:

1. Choose a set of poke modes **RMmodesDM** for the linear calibration
2. Measure the corresponding linear response **RMmodesWFS**
3. Perform PCS using SVD to compute **CMmodesWFS** and **CMmodesDM**

