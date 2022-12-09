# Overview
This page provides an overview summary of Erich Clever's AESD Final Project, including a demo video

# Video Outline

[Tegra Demo distribution attempt at running the Jetson-Voice container ](https://user-images.githubusercontent.com/16659086/206741785-2abd1377-69f9-46c5-96fb-f91ae79f7914.mp4)

This video demonstrates the setup of the Natural Language Processor on the Jetson TX2. NVIDIA developers have produced various docker containers for their platforms and I am attempting to run one on the Tegra Demo distribution provided by the maintainers of the meta-tegra Yocto BSP layer.

## Challenges
#Yocto package management

I am still quite uncertain about how each image is supposed to be structured within a Yocto project, but I have learned that each image has its own recipe file with sub-recipes included using RDEPENDS which repeat this pattern for packages that those recipes require. I struggled with this quite a bit initially when trying to decipher the IM.X Jailhouse recipe on OpenEmbedded. In hindsight, this recipe is actually pretty simple to follow and I plan on trying to implement it again.

## Lessons Learned
1. Account for Kernel build time

Kernel image builds are very resource-intensive and if the build needs to be completed in a reasonable amount of time, all the resources should be dedicated to the build, which may cause the host system to be very strained and slow. I was still testing out new versions of the L4T demo builds near the deadline, as I had recently updated the project scope to run a docker image and was having difficulties matching the correct tag versions of the container and L4T. I built many times over the course of a few days and it was frustrating to try and work on other aspects or projects while I was in the process of building.

2. Ensure compatibility

One of the ways that the issues from lesson 1 could have been avoided altogether is through careful inspection of the desired software and tools to ensure that they are compatible in the first place.