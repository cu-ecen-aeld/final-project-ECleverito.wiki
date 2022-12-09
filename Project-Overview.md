# Overview
With the exciting plethora of powerful SoC options currently available on the market, it is an exciting time for embedded systems developers. Nevertheless, more proprietary designs are often supplied with heavily-customized Linux kernels that can add latency to I/O operations. In order to retain the benefits of a robust operating system offered by the Linux kernel while also being real-time, a hypervisor can potentially be used to host a guest RTOS running on a single CPU core alongside the Linux Kernel.

My project will demonstrate such a system on an NVIDIA Jetson TX2, which will run Jailhouse, a hypervisor developed by Siemens. A single core will be partitioned to run FreeRTOS, and will be used to control a smart LED array. The remaining cores will run a Linux Tegra image built with Yocto, and will make use of the TX2's GPU to perform natural language processing to allow a user to vocally specify a color for the LEDs. The color will be relayed to the RTOS through shared memory between the partitions.

![HW diagram](https://user-images.githubusercontent.com/16659086/200247692-2b5a6f1f-2d47-4108-86d1-5b5fa0361d5a.png)

## Scope Update - 11/30/22
Due to difficulties in implementing Jailhouse, the scope of the project has been reduced in the interest of time. No longer will a hypervisor be used on the TX2. Instead, the focus of the project will simply be to run one of Dusty's Jetson-Voice containers on a Linux for Tegra build that is adapted to be able to do this. The resulting build will need to have support for Docker, TensorFlow, and CUDA, among other features.

# Target Build System
The Linux Tegra image will be built using Yocto

# Hardware Platform
NVIDIA Jetson TX2

I have obtained a Jetson TX2 dev kit

# Open Source Projects Used
[Tegra Demo distro for running Docker and NVIDIA-approved containers. Dunfell r32.6.1 branch.]
(https://github.com/OE4T/tegra-demo-distro/tree/dunfell-l4t-r32.6.1)

[NVIDIA Jetson ASR Container Library by Dustin Franklin]
(https://github.com/dusty-nv/jetson-voice)

[Jailhouse Hypervisor (Removed from scope)]
(https://github.com/siemens/jailhouse)

[Picovoice Edge Voice AI Platform (Removed from scope)]
(https://github.com/Picovoice)

[FreeRTOS (Removed from scope)]
(https://github.com/FreeRTOS)

# Previously Discussed Content
* Building Linux kernels with Yocto
* Docker

# New Content
* Hypervisors
* GPU APIs and application-programming

# Source Code Organization
[Previous Yocto project when attempting Jailhouse setup](https://github.com/ECleverito/AESD-final-project-yocto)

[Fork of Tegra Demo distribution modified for running NVIDIA Jetson-Voice container r32.6.1](https://github.com/ECleverito/tegra-demo-distro)

# Schedule Page
https://github.com/cu-ecen-aeld/final-project-ECleverito/wiki/Schedule





