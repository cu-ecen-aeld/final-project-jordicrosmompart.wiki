# Overview
This page provide's an overview of Jordi Cros Mompart's contribution to the AESD Final Project
# Video Outline
Video link: https://drive.google.com/file/d/17RAjoL-ew7cvpU-F1oKjYd-ookR_MqKL/view?usp=sharing

The video covers the following contents:
* Project overview - Components, Goal, and Individual Work Assigned
* Buildroot setup for server BeagleBone
* HM11 Northbound Interface
* User-Space Socket Server
* Implementation demonstration
## Challenges
* Establish a clear API to control the HM11 module: AT commands are used to control HM11, and the user should be agnostic of their usage. The challenge has been to give the user an API through IOCTL that only requires specific input (MAC address, the role of the device, etc.), and perform error checks to these.
* Socket Server handles multiple clients and HM11 accesses concurrently without blocking. -
## Lessons Learned
* How slow it is to debug unwilling behavior in the kernel (perform changes, build a new image, flash it, check the kernel logs, and repeat).
* Datasheets sometimes are not accurate enough, and reverse engineering hardware components is valuable for Driver Development.
* Designing/Implementing both user-space applications and kernel modules gives me a broad understanding of the interactions between both spaces, and the importance of error checking of all functions used, to have a more robust/resilient binary.

