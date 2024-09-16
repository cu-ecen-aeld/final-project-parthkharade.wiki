# Overview

The objective of the project is to develop a Spotify Dock a device capable of displaying and controlling live Spotify playback.

We'll be using 2 devices. A Raspberry Pi 3B which will serve as the dock, interfacing with and LCD display and buttons for user interface, and a Raspberry Pi 4B which will fetch data using Spotify APIs. The 2 devices will communicate using sockets to exchange data and command.

## Raspberry Pi 3B
* Acts as a socket server and accepts incoming data ( _data fetched from the Spotify API_ ).
* Acts as a socket client and sends user commands( _issued by pressing buttons_ ) to the Raspberry Pi.
* Displays the data on the 20x4 LCD display using I2C.
* Interfaces with the buttons using GPIO.

## Raspberry Pi 4B
* Fetches data from the Spotify database about the content being currently streamed.
* Parses the data using jQuery.
* Send data over the socket to the other Raspberry Pi 3B.

# Learning Objectives
* Building and flashing a custom Linux Image for actual Hardware. 
* Learn how to use public APIs to fetch data.
* Interfacing and I2C ( LCD Display ) device with an Embedded Linux Board.
* Interfacing buttons using GPIO.

## System Block Diagram

![System Block Diagram](https://github.com/cu-ecen-aeld/final-project-parthkharade/blob/master/Photos/System.jpg)
![System Block Diagram Updated](https://github.com/cu-ecen-aeld/final-project-parthkharade/blob/master/Photos/SystemUpdated.jpg)

# Target Build System

* We will be using Buildroot as out target build system.

# Hardware Platform
* Raspberry Pi 3B ( Loaned from EE Store )
* Raspberry Pi 4B ( self sourced )

# Other Hardware
* 20 x 4 LCD Display ( Self Sourced )

# Open Source Projects Used
* [jQuery](https://jquery.com/)
* [Spotify API Reference](https://developer.spotify.com/documentation/web-api)
* [Buildroot](https://buildroot.org/)
* [cURL](https://curl.se/)

# Previously Discussed Content

* Socket Server

# New Content
* libcurl library to fetch data using https API requests.
* Socket Client.
* LCD interface using I2C.
* Button interface using GPIO.

# Shared Material
None. Will update when required.

# Source Code Organization
[Raspberry Pi 4B](https://github.com/cu-ecen-aeld/final-project-parthkharade)   
[Raspberry Pi 3B Buildroot](https://github.com/cu-ecen-aeld/final-project-pranjalgupta1901)   
[Raspberry Pi 3B Application Code](https://github.com/pranjalgupta1901/ECEN-5713-Final-Project)

# Group Overview
* Pranjal Gupta
  * Raspberry Pi 3B Buildroot bringup.
  * LCD Interface
  * GPIO Interface
  * Socket Server

* Parth Kharade 
  * Raspberry Pi Buildroot Bringup
  * GPIO Interface
  * Fetching data from the Spotify App using curl requests. Parsing using jQuery.
  * Socket Client 

## Stretch Goals
* Pranjal Gupta
  * Parallel LCD interface using GPIO.
* Parth Kharade
  * Integrating an E-Ink Display into the Dock, to display album art in monochrome. I want to expand on this project which I made for [ECEN-5613](https://github.com/parthkharade/Eink-DeskClock)

# Schedule Page
## [Schedule Page](https://github.com/users/parthkharade/projects/1/views/1)

# Student Video Demos
* [Pranjal Gupta Final Project Video](https://github.com/cu-ecen-aeld/final-project-parthkharade/wiki/Pranjal-Gupta's-Final-Project-Video)
* [Parth Kharade Final Project Video](https://github.com/cu-ecen-aeld/final-project-parthkharade/wiki/Video-Demo-Parth-Kharade)