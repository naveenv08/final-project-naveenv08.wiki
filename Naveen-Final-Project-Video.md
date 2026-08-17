# Overview

This page provides an overview of my contribution to the Motion Detection and Monitoring System final project.

# Video Outline

See [Final Project Demo Video](https://drive.google.com/file/d/1NARrL9svEz_cx_U7Szw7aDJMeWqaSBzf/view?usp=drivesdk)

The video demonstrates:

- Introduction of the SAM9X75 Curiosity Board, USB camera, LVDS display, and PIR sensor
- Demonstration of the complete hardware setup and connections
- Overview of how the camera, EGT application, and PIR sensor work together
- Booting the Buildroot Linux image on the SAM9X75 Curiosity Board
- Automatic startup of the EGT application, camera, and PIR driver after boot
- Demonstration of the EGT display and live camera view
- Demonstration of PIR-based motion detection
- Triggering image capture by pressing the button and detecting motion in front of the PIR sensor
- Verification of the captured image through the "Image saved" message on the terminal

# Challenges

- Integrating the custom application and PIR driver into the Buildroot environment
- Integrating PIR motion detection with the camera and EGT application
- Configuring the application for automatic startup using systemd

# Lessons Learned

The most important topics I learned from this project were:

- Buildroot external tree and package integration
- Linux kernel module development and cross-compilation
- GStreamer camera pipeline integration
- EGT-based embedded GUI development
- systemd service configuration for embedded Linux
- End-to-end embedded system validation