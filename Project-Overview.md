## **Project Goals and Motivation**
The goal of this project is to develop an embedded Linux-based Motion Detection and Monitoring System capable of detecting motion, capturing images, and providing live camera monitoring on an LVDS display.
The system uses a USB camera for video monitoring and a GPIO-based PIR (Passive Infrared) sensor for motion detection. When motion is detected through the PIR sensor, the system captures the latest frame from the camera and stores it locally in the root file system. The camera output and motion detection status are displayed on the LVDS display connected to the SAM9X75 Curiosity Board.

### **Goals**
* Motion detection using a GPIO-based PIR sensor. 
* Capture an image when motion is detected. 
* USB camera live monitoring. 
* Display camera output on the LVDS display. 
* Display motion detection status on the GUI. 
* Integrate the PIR driver and application into the Buildroot system. 
* Automatically load the PIR driver and start the application during boot. 

### **Motivation**
The motivation for this project is to apply embedded Linux concepts to a practical motion detection and monitoring system. The project combines hardware interfacing, Linux driver development, camera capture, image handling, and embedded system integration on the SAM9X75 Curiosity Board.

## **Block diagram**
<img width="1030" height="756" alt="image" src="https://github.com/user-attachments/assets/136cd18c-5403-4da7-b321-c491c66c0970" />

## **Target Build System**
Buildroot is selected as the build system for the project to create the embedded Linux image for the SAM9X75 Curiosity Board.
The project will extend the existing Microchip Buildroot configuration to include:
* The hello_egt monitoring application 
* The GPIO-based PIR kernel driver 
* Camera support through the Linux V4L2 interface 
* Required application libraries and dependencies 
* Boot-time configuration to load the PIR driver and launch the monitoring application

## **Hardware Platform**
Microchip SAM9X75 Curiosity Board
The project is implemented on the SAM9X75 Curiosity Board, which serves as the main embedded Linux platform.
Hardware Components
* SAM9X75 Curiosity Board – runs the embedded Linux system and application. 
* USB Camera – provides live video frames and image capture. 
* GPIO-based PIR Sensor – detects motion through a GPIO input. 
* LVDS Display – displays the camera view and motion detection status. 
The project uses the existing Linux and Buildroot support available for the SAM9X75 platform.

## **Open Source Projects Used**
The project uses the following additional open-source projects:
* GStreamer - https://gstreamer.freedesktop.org/
* EGT - https://github.com/linux4sam/egt

## **Previously Discussed Content**
The following concepts from previous assignments and course lectures will be used in this project:
* Embedded Linux and Buildroot development 
* Buildroot external tree configuration 
* Linux kernel configuration 
* Linux kernel module development 
* Device driver fundamentals 
* Linux application development 
* Linux startup and init scripts 
* Makefile-based application development  
* Multithreading fundamentals

## **Content Not Yet Discussed / New Content**
The following topics are additional areas that will be explored and implemented as part of this project:
* GPIO-based PIR motion detection using a custom Linux kernel driver 
* Motion-triggered camera frame capture 
* USB camera integration using V4L2 
* Camera frame handling between the application and display 
* EGT-based graphical interface development 

## **Source Code Organization**
The project source code and Buildroot integration are maintained in the final project repository:
Project Repository: (https://github.com/naveenv08/final-project-naveenv08)

The repository will contain the project source code and Buildroot integration.
Buildroot Integration
The project will be integrated into the Microchip Buildroot external tree. The Buildroot integration will contain the configuration and build files required to:
* Enable the project through menuconfig 
* Build the hello_egt application 
* Build the pir_driver.ko kernel module 
* Install the required files into the target filesystem 
* Configure automatic startup of the system

## **Project Team**
This is an individual project.
Naveen V — Project Developer
Responsibilities include:
* Project planning and design 
* Buildroot integration 
* PIR driver development 
* Camera integration 
* Application development 
* Hardware and software integration 
* System testing and validation 
* Project documentation

## **Schedule page**
The project schedule is maintained in the GitHub Projects page: (https://github.com/users/naveenv08/projects/2)

## Student Video Demos
- [Naveen Final Project Video](https://github.com/naveenv08/final-project-naveenv08/wiki/Naveen-Final-Project-Video)
