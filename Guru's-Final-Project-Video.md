# Overview
This page provides an overview of Guruprashanth Krishnakumar's contribution to the AESD Final Project
# Video Outline
The video covers the following contents:
* Project overview - Components, Goal, and Individual Work Assigned
* UART patch to enable UARTs 1,4 and 5 on Beaglebone Black
* Implementing custom UART driver (focus on modifications done to the [sample](https://alexrhodes.io/blog/post/22/) driver).
* Interfacing HM-11 with the UART driver for the IOCTL commands.
* Implementation demonstration.

Video can be found [here](https://drive.google.com/file/d/1ElH2AkyF2aPOgQ6lXvo4ggBlBqVc9v07/view?usp=share_link)
## Challenges
* Enabling UART on Beaglebone Black was challenging because the device tree source has been changed in the latest BeagleBone repo. Identifying the sources of change and why the existing patches do not work was very challenging. Finally, older version of the repo was used for compatibility.
* Handling the several concurrency issues present in the sample UART driver leveraged was hard. Some concurrency issues include race condition in the read function when it wakes up in the wake queue and the lack of locking in the write function which could cause mixing up of messages if multiple processes tried to write to the same UART at the same time.
* Interfacing the HM-11 with the UART driver was also challenging as a mixture of fixed and timed waits had to be implemented as the response expected from the HM-11 driver varied based on the IOCTL commands and all possible responses had to be handled while ensuring that the HM-11 driver would not hang while waiting for response that never came.
* Managing memory for various memory leak cases was challenging as there are many conditions under which a memory leak could occur and they are not immediately apparent.

## Lessons Learned
* Learned how device trees work and how they can be patched.
* Learned about platform devices/drivers and how the kernel matches them with probe function and compatibility strings.
* Understood the complexities involved in writing device drivers.
* Learned how to use various concurrency primitives such as mutexes and semaphores and how to think about various concurrency issues that can possibly occur when the drivers are in use and how to handle them.
* Understood the complexities of dynamic memory management.

