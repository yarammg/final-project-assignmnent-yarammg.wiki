# Project Overview

## Overview

<img width="1024" height="960" alt="image" src="https://github.com/user-attachments/assets/ea5601fe-a80b-4a6d-a632-9e83bcc20b98" />


The project builds a small Linux system that runs on an NVIDIA Jetson board (like the Xavier NX).
It connects to an SHT3x sensor, which measures temperature and humidity using an I²C connection (two wires for communication).

The system then:

* Reads the sensor data from the Linux filesystem (the kernel driver makes it available there).

* Runs a small program (daemon) that takes this data and serves it over the network — so other devices or applications can ask for it using HTTP (like a mini web server).

* It also supports remote updates using Mender, meaning you can update the software on the Jetson safely without being physically near it.

## Target Build System

The build system will be Yocto with the meta-tegra layer. For the OTA, mender framework will be used.

## Hardware Platform

Jetson Xavier NX or AGX + SHT3x sensor (I²C) Sensor SHT3x (e.g., SHT30, SHT31), I²C, 3.3V Interface I²C bus.

## Open Source Projects Used

* Yocto Base: Poky distribution 
* BSP Layer: meta-tegra (https://github.com/OE4T/meta-tegra)
* Mender: https://github.com/mendersoftware/mender

## Previously Discussed Content
Some input and scripts from the last courses regarding yocto

## New Content
* Mender
* I2C
* HTTP

## Shared Material
NA

## Source Code Organization
Yocto Repository will be hosted at (https://github.com/yarammg/final-project-assignmnent-yarammg)

## Team project members:
Yarammg (https://github.com/yarammg)

## Schedule Page
https://github.com/users/yarammg/projects/2/views/1
