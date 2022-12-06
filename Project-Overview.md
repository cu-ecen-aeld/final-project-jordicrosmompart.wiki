# Overview
This project aims to put into practice all the knowledge learned in ECEN 5713 - Advanced Embedded Software Development. The project consists of developing a Loadable Kernel Module (Linux) that communicates with a UART-based Bluetooth Low Energy Module (HM-11), allowing users of a BeagleBone to use BLE for different purposes. As a proof of concept, this project also designs a user-space program that uses the LKM to establish a connection with a heart rate sensor (BLE device) and routes the measurement to another system over a TCP socket connection.
## Required Goals
* Implement a UART driver
* Implement a driver for the HM-11 BLE device that makes use of the custom UART driver
  * Device Discovery
  * Service Discovery
  * Characteristic Discovery
  * Enable/Disable Notification/Indication of any Characteristic
  * Read/Write operations
* User-space software 
  * Uses file operations to interact with the HM-11 driver
  * Establishes connection with a Suunto Smart Sensor
  * Forwards measurements received by the HM-11 driver to another system over a socket-based TCP connection
    * The other system prints the received data over UART
## Stretch Goals
* Implement an SPI driver
* Implement a driver for the ST7735 LCD that makes use of the custom SPI driver
* The LCD is updated through user-space file operations to show the last heart rate measurement received through the TCP communication

## Project Motivations
* To improve our skills in Linux Device Drivers by implementing a driver for physical modules from scratch
* To learn about Loadable Kernel Module stacking
* To give a complete interface to user-space to fully manage a hardware device
* To merge all the background in bare-metal software development with the OS concepts learned in this course

## Block Diagram
![Final Project block iagram](https://github.com/cu-ecen-aeld/final-project-jordicrosmompart/blob/master/buildroot_server/wiki/blockdiagram.JPG)

# Target Build System
The build system used for this Project is Buildroot. 

# Hardware Platform
Two BeagleBone Black will be used to develop this project.

# Open Source Projects Used
Other than the Buildroot environment, several open-source sources useful for the project are listed below. Nevertheless, the implementation will not contain leveraged code.
* UART [Akshay Patwaradhan's UART work on BeagleBone](https://github.com/AkshayPatwardhan/BBB-UART) and [Alex Rhodes' UART work on BeagleBone](https://alexrhodes.io/blog/post/22/)
* SPI: [Sumik Chakka's SPI work on BeagleBone](https://github.com/sumikchakka/beaglebone-black)

# Previously Discussed Content
* LKM character driver development (Assignments 7-9, development of aesd-char-driver)
* System Programming (sockets, file operations, threading, synchronization) (Assignments 3 and later)
* Customizing and building a kernel image with Buildroot (Assignments 5, 7, and 8)

# New Content
* Interfacing with real hardware through LKM drivers
* Handling communication with the hardware via interrupts
* LKM stacking
* Release and flash a kernel image for a non-emulated device

# Shared Material
Does not apply

# Source Code Organization
* Buildroot repository is hosted at https://github.com/cu-ecen-aeld/final-project-jordicrosmompart/
* LKM/Application source code is hosted at https://github.com/cu-ecen-aeld/final-project-GuruprashanthKrishnakumar

# Group Overview
* Guruprashanth Krishnakumar - Embedded Firmware Engineer - (gukr5411@colorado.edu)
  * UART Driver Design and Development
  * Heart Rate Monitoring Server
* Jordi Cros Mompart - Firmware Engineer with focus on Embedded Systems - (jocr9426@colorado.edu):
  * Buildroot environment bringup
  * HM-11 Driver design and development (file ops interface, communication with UART driver)
  * Heart Rate Monitoring Client

# Schedule Page
The schedule page can be found at [Schedule](https://github.com/cu-ecen-aeld/final-project-jordicrosmompart/wiki/Schedule)