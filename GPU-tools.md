


# 1. NVIDIA driver

## 1.1. Blacklist Nvidia nouveau driver

    echo blacklist nouveau > /etc/modprobe.d/blacklist-nvidia-nouveau.conf
    echo options nouveau modeset=0 >> /etc/modprobe.d/blacklist-nvidia-nouveau.conf

Confirm the content of the new modprobe config file:

    cat /etc/modprobe.d/blacklist-nvidia-nouveau.conf
    #> blacklist nouveau
    #> options nouveau modeset=0


Regenerate initramfs: 

    sudo update-initramfs -u
    
Then reboot.

## 1.2. Install driver

    cd $HOME
    mkdir -p soft
    cd soft
    wget us.download.nvidia.com/XFree86/Linux-x86_64/430.34/NVIDIA-Linux-x86_64-430.34.run
    chmod +x NVIDIA-Linux-x86_64-430.34.run 
    ./NVIDIA-Linux-x86_64-430.34.run -x
    sudo -i
    cd /home/scexao/soft/NVIDIA-Linux-x86_64-430.34/
    export IGNORE_PREEMPT_RT_PRESENCE=1
    ./nvidia-installer

If prompted, answer as follows:
- "Register kernel module" -> **NO**
- "Unable to find 32bit install" -> **OK**
- "An incomplete installation of libglvnd was found. All of the essential libglvnd libraries are present, but one or more optional components are missing. Do  you want to install a full copy of libglvnd? This will overwrite any existing libglvnd libraries." -> **Install and Overwrite**
- "Would you like to run the nvidia-xconfig utility to automatically update your X configuration file so that the NVIDIA X driver will be used when you restart X?  Any pre-existing X configuration file will be backed up." -> **NO**




# 2. CUDA 

## 2.1. Install

    cd ${HOME}/soft
    wget https://developer.nvidia.com/compute/cuda/10.1/Prod/local_installers/cuda_10.1.168_418.67_linux.run
    chmod +x cuda_10.1.168_418.67_linux.run

Run the installer:

    sudo ./cuda_10.1.168_418.67_linux.run

- accept EULA
- unselect nvidia driver (already installed)
- select install

NOTE: these lines have been added to profile file:
```
export PATH=$PATH:/usr/local/cuda-10.1/bin
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/usr/local/cuda-10.1/lib64
```

Note: To uninstall the CUDA Toolkit, run the uninstall script in /usr/local/cuda-10.q/bin


## 2.2. Test

Check CUBLAS performance

    cd /home/scexao/NVIDIA_CUDA-10.1_Samples/0_Simple/matrixMulCUBLAS
    make
    ./matrixMulCUBLAS 

Output:

```
[Matrix Multiply CUBLAS] - Starting...
GPU Device 0: "GeForce RTX 2080 Ti" with compute capability 7.5

GPU Device 0: "GeForce RTX 2080 Ti" with compute capability 7.5

MatrixA(640,480), MatrixB(480,320), MatrixC(640,320)
Computing result using CUBLAS...done.
Performance= 5042.82 GFlop/s, Time= 0.039 msec, Size= 196608000 Ops
Computing result using host CPU...done.
Comparing CUBLAS Matrix Multiply with CPU results: PASS

NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.
```

NOTE: To run graphics examples:

    sudo apt-get install libglu1-mesa libxi-dev libxmu-dev libglu1-mesa-dev freeglut3 freeglut3-dev


# 3. MAGMA

Install OpenBLAS, LAPACK, and gfortran:

    sudo apt-get install libopenblas-base libopenblas-dev
    sudo apt-get install liblapack-dev
    sudo apt install gfortran

Select the compute capability for GPU(s) installed on your system. See table below for examples.

GPU | Compute capability   | Architecture
------|-----------------------------------|---------------
RTX2080Ti  |  7.5     | Turing
GTX1080Ti  | 6.1   | Pascal
GTX980Ti    |  5.2  | Maxwell


Install magma:

    cd ${HOME}/soft
    wget icl.utk.edu/projectsfiles/magma/downloads/magma-2.5.1-alpha1.tar.gz
    gunzip magma-2.5.1-alpha1.tar.gz
    tar -xvf magma-2.5.1-alpha1.tar
    cd magma-2.5.1-alpha1
    mkdir build
    cd build
    cmake -DGPU_TARGET='sm_75,sm_61,sm_52' ..
    make -j20
    sudo make install
    
```
?? Add to .bashrc:
export LD_LIBRARY_PATH=/usr/local/magma/lib:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/magma/lib/pkgconfig/
```



