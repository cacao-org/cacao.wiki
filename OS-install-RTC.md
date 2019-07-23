# 1. OS Install - Introduction

## 1.1. Overview

We recommend using a real-time (RT) Linux kernel for optimal performance, although any recent Linux OS will work well with cacao.

This page describes RT linux installation for Ubuntu distribution. The page is updated from time to time to keep up with recent kernel versions.

## 1.2. Key elements

The following elements will be installed on the system:

- Ubuntu OS (recent distribution)
- RT kernel (patched)
- NVIDIA driver
- CUDA library

Before proceeding, we will need to check intercompatibility between these elements. We have validated that the following versions work together (Jul 2019):

- Ubuntu 19.04 (based on Kernel 5.0.0-20-generic)
- Kernel 5.2.1 (latest stable kernel 2019-07-14)
- PREEMPT_RT patch version 5.2.1-rt1
- NVIDIA driver 430.34
- CUDA 10.1

Try to keep the kernel version in the distribution and the kernel you willl compile as close as possible.

---

# 2. Install defaut OS

**NOTE: Instruction for [Ubuntu 19.04 server](https://ubuntu.com/download/server)**

Start with a standard installation of a recent Ubuntu distribution. The server distribution is preferred over desktop, as we will not be using a local desktop environment.

Instructions for a USB key install:

- Pick install Ubuntu Server
- Pick language English
- Accept default keyboard choice
- Chose Install Ubuntu
- select interface (shows DHCP connection)
- skip proxy
- skip mirror
- Pick Manual partitioning
- Select drive on which to install
- Add main partition as needed. For example, for a 1 TB drive, pick 900GB for the main partition, mount point "/", btrfs format -> create
- Add ~20GB swap -> create
- Done
- setup user
- skip server snaps

Install, and reboot.

    uname -a
    #> Linux scexaortc 5.0.0-20-generic #21-Ubuntu SMP Mon Jun 24 09:32:09 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux


# 3. Real-time Kernel

## 3.1. Grub config

Before installing new kernel, enable grub screen.
Change GRUB_TIMEOUT to 10 in /etc/default/grub (sudo needed):

    GRUB_TIMEOUT=10

 Apply change:
 
    sudo update-grub

Check current entries:

    grep menuentry /boot/grub/grub.cfg


For real-time high performance add kernel boot options
First, disable curtin settings: comment the GRUB_CMDINE_LINUX_DEFAULT line in the curtin file:

    sudo vim /etc/default/grub.d/50-curtin-settings.cfg

Misc grub settings (TBD):

- Add “intel_pstate=disable” to GRUB_CMDINE_LINUX_DEFAULT entry in /etc/default/grub (sudo needed)

See these links:

- https://wiki.linuxfoundation.org/realtime/start
- https://wiki.linuxfoundation.org/realtime/documentation/howto/applications/preemptrt_setup
- https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel
- https://medium.freecodecamp.org/building-and-installing-the-latest-linux-kernel-from-source-6d8df5345980
- https://medium.com/@patdhlk/realtime-linux-e97628b51d5d
- https://elinux.org/images/c/c8/Debugging_Methodologies_for_Realtime_Issues_in_Linux_Systems.pdf



## 3.2. Getting the sources

Get latest kernel (5.2.1), found on https://www.kernel.org/:

    wget https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-5.2.1.tar.xz

And the corresponding patch, found on https://wiki.linuxfoundation.org/realtime/start:

    wget http://cdn.kernel.org/pub/linux/kernel/projects/rt/5.2/patch-5.2-rt1.tar.xz


## 3.3. Patching the kernel

Unpack the archives and patch the Linux kernel:

    xz -cd linux-5.2.1.tar.xz | tar xvf -
    xzcat ../patch-5.2-rt1.patch.xz | patch -p1

## 3.4. Kernel compilation

Pre-requisites to compile kernel:

    sudo apt install make
    sudo apt-get install kernel-package  # Not needed ?
    sudo apt-get install libncurses-dev flex bison libssl-dev wget
    sudo apt install git build-essential linux-source fakeroot libncurses5-dev libssl-dev ccache


Before compiling the kernel, we need to configure which modules are to be included and which ones are to be left out.
There are many ways to go about doing this.
An easy and straightforward way to do this is to first copy your existing kernel config file and then use ‘menuconfig’ to make changes (if necessary). This is the fastest way to do it and probably, the safest.


    cp /boot/config-$(uname -r) .config 
    make menuconfig
    make -j 20
    sudo make modules_install -j 8
    sudo make install


## 3.5. Reboot

Once the kernel and its modules are compiled and installed, we want to be using the new kernel the next time we boot up.
For this to happen, we need to use the following command:

    sudo update-initramfs -c -k  $(uname -r) 


Then, use the following command, which automatically looks for the kernels present in the /boot folder and adds them to the grub’s config file.

    sudo update-grub 

Now, restart the system and you should see that the new kernel is added to the boot loader entries.


